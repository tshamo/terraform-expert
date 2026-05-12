# 08 - AWS Networking

Multi-VPC design, VPC peering, Transit Gateway, Route53, and CloudFront.

---

## VPC Peering

```
VPC A (10.0.0.0/16) ←──── peering ────→ VPC B (10.1.0.0/16)
```

```hcl
resource "aws_vpc_peering_connection" "main" {
  vpc_id        = aws_vpc.main.id        # requester
  peer_vpc_id   = aws_vpc.shared.id     # accepter
  peer_region   = "us-west-2"
  auto_accept   = true                  # only works same account, same region

  accepter {
    allow_remote_vpc_dns_resolution = true
  }

  requester {
    allow_remote_vpc_dns_resolution = true
  }

  tags = { Name = "main-to-shared" }
}

# Routes must be added manually on both sides
resource "aws_route" "main_to_shared" {
  route_table_id            = aws_route_table.private.id
  destination_cidr_block    = "10.1.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.main.id
}

resource "aws_route" "shared_to_main" {
  route_table_id            = aws_route_table.shared_private.id
  destination_cidr_block    = "10.0.0.0/16"
  vpc_peering_connection_id = aws_vpc_peering_connection.main.id
}
```

**VPC Peering limits:** Non-transitive — VPC A peered with B and C doesn't mean B can reach C through A. No overlapping CIDRs. No edge-to-edge routing (VPN, Direct Connect, IGW). Becomes unmanageable at scale — use Transit Gateway instead.

---

## Transit Gateway

Hub-and-spoke model — all VPCs connect to the TGW, which routes between them.

```
   VPC A          VPC B          VPC C
     │              │              │
     └──────── [Transit Gateway] ──┘
                    │
              VPN / Direct Connect
                    │
                On-premises
```

```hcl
resource "aws_ec2_transit_gateway" "main" {
  description                     = "Main Transit Gateway"
  amazon_side_asn                 = 64512
  default_route_table_association = "disable"   # use custom route tables
  default_route_table_propagation = "disable"
  auto_accept_shared_attachments  = "disable"
  dns_support                     = "enable"

  tags = { Name = "main-tgw" }
}

# Attach VPCs to TGW
resource "aws_ec2_transit_gateway_vpc_attachment" "main" {
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  vpc_id             = aws_vpc.main.id
  subnet_ids         = aws_subnet.private[*].id

  transit_gateway_default_route_table_association = false
  transit_gateway_default_route_table_propagation = false

  tags = { Name = "main-vpc-attachment" }
}

resource "aws_ec2_transit_gateway_vpc_attachment" "shared" {
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  vpc_id             = aws_vpc.shared.id
  subnet_ids         = aws_subnet.shared_private[*].id

  tags = { Name = "shared-vpc-attachment" }
}

# Custom route table — control which VPCs can reach which
resource "aws_ec2_transit_gateway_route_table" "main" {
  transit_gateway_id = aws_ec2_transit_gateway.main.id
  tags               = { Name = "main-rt" }
}

resource "aws_ec2_transit_gateway_route_table_association" "main" {
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.main.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.main.id
}

resource "aws_ec2_transit_gateway_route_table_propagation" "shared_to_main" {
  transit_gateway_attachment_id  = aws_ec2_transit_gateway_vpc_attachment.shared.id
  transit_gateway_route_table_id = aws_ec2_transit_gateway_route_table.main.id
}

# Add routes in VPCs pointing to TGW
resource "aws_route" "to_shared_via_tgw" {
  route_table_id         = aws_route_table.private.id
  destination_cidr_block = "10.1.0.0/16"
  transit_gateway_id     = aws_ec2_transit_gateway.main.id
}
```

---

## Route53 — DNS management

```hcl
# Public hosted zone
resource "aws_route53_zone" "public" {
  name = "example.com"
}

# A record for ALB (alias — no extra charge, health-aware)
resource "aws_route53_record" "web" {
  zone_id = aws_route53_zone.public.zone_id
  name    = "www"
  type    = "A"

  alias {
    name                   = aws_lb.main.dns_name
    zone_id                = aws_lb.main.zone_id
    evaluate_target_health = true
  }
}

# Private hosted zone (internal DNS, only resolvable inside VPC)
resource "aws_route53_zone" "private" {
  name = "internal.example.com"

  vpc {
    vpc_id = aws_vpc.main.id
  }
}

resource "aws_route53_record" "database" {
  zone_id = aws_route53_zone.private.zone_id
  name    = "db.internal.example.com"
  type    = "CNAME"
  ttl     = 60
  records = [aws_db_instance.main.address]
}
```

### Route53 Health Checks and Failover

```hcl
resource "aws_route53_health_check" "primary" {
  fqdn              = "primary.example.com"
  port              = 443
  type              = "HTTPS"
  resource_path     = "/health"
  failure_threshold = 3
  request_interval  = 10
}

resource "aws_route53_record" "primary" {
  zone_id = aws_route53_zone.public.zone_id
  name    = "api.example.com"
  type    = "A"
  set_identifier = "primary"

  failover_routing_policy {
    type = "PRIMARY"
  }

  health_check_id = aws_route53_health_check.primary.id

  alias {
    name                   = aws_lb.primary.dns_name
    zone_id                = aws_lb.primary.zone_id
    evaluate_target_health = true
  }
}

resource "aws_route53_record" "secondary" {
  zone_id = aws_route53_zone.public.zone_id
  name    = "api.example.com"
  type    = "A"
  set_identifier = "secondary"

  failover_routing_policy {
    type = "SECONDARY"
  }

  alias {
    name                   = aws_lb.secondary.dns_name
    zone_id                = aws_lb.secondary.zone_id
    evaluate_target_health = true
  }
}
```

---

## ACM Certificate + DNS validation

```hcl
resource "aws_acm_certificate" "main" {
  domain_name               = "example.com"
  subject_alternative_names = ["*.example.com"]
  validation_method         = "DNS"

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_route53_record" "cert_validation" {
  for_each = {
    for dvo in aws_acm_certificate.main.domain_validation_options :
    dvo.domain_name => {
      name   = dvo.resource_record_name
      record = dvo.resource_record_value
      type   = dvo.resource_record_type
    }
  }

  zone_id         = aws_route53_zone.public.zone_id
  name            = each.value.name
  records         = [each.value.record]
  type            = each.value.type
  ttl             = 60
  allow_overwrite = true
}

resource "aws_acm_certificate_validation" "main" {
  certificate_arn         = aws_acm_certificate.main.arn
  validation_record_fqdns = [for record in aws_route53_record.cert_validation : record.fqdn]
}
```

---

## CloudFront

```hcl
resource "aws_cloudfront_distribution" "main" {
  enabled             = true
  is_ipv6_enabled     = true
  default_root_object = "index.html"
  aliases             = ["www.example.com"]

  # S3 origin with Origin Access Control
  origin {
    domain_name              = aws_s3_bucket.website.bucket_regional_domain_name
    origin_id                = "S3-website"
    origin_access_control_id = aws_cloudfront_origin_access_control.main.id
  }

  # ALB origin
  origin {
    domain_name = aws_lb.main.dns_name
    origin_id   = "ALB-api"

    custom_origin_config {
      http_port              = 80
      https_port             = 443
      origin_protocol_policy = "https-only"
      origin_ssl_protocols   = ["TLSv1.2"]
    }
  }

  default_cache_behavior {
    target_origin_id       = "S3-website"
    viewer_protocol_policy = "redirect-to-https"
    allowed_methods        = ["GET", "HEAD"]
    cached_methods         = ["GET", "HEAD"]
    compress               = true

    forwarded_values {
      query_string = false
      cookies { forward = "none" }
    }

    min_ttl     = 0
    default_ttl = 86400
    max_ttl     = 31536000
  }

  ordered_cache_behavior {
    path_pattern           = "/api/*"
    target_origin_id       = "ALB-api"
    viewer_protocol_policy = "https-only"
    allowed_methods        = ["DELETE", "GET", "HEAD", "OPTIONS", "PATCH", "POST", "PUT"]
    cached_methods         = ["GET", "HEAD"]

    forwarded_values {
      query_string = true
      headers      = ["Authorization", "Origin"]
      cookies { forward = "all" }
    }

    min_ttl     = 0
    default_ttl = 0
    max_ttl     = 0
  }

  price_class = "PriceClass_100"   # US/EU only (cheaper)

  viewer_certificate {
    acm_certificate_arn      = aws_acm_certificate.main.arn
    ssl_support_method       = "sni-only"
    minimum_protocol_version = "TLSv1.2_2021"
  }

  restrictions {
    geo_restriction {
      restriction_type = "none"
    }
  }

  web_acl_id = aws_wafv2_web_acl.main.arn
}
```

---

## Interview questions

**Q: When would you use VPC Peering vs. Transit Gateway?**

VPC Peering is simple, free (only data transfer charges), and sufficient for a small number of VPCs that need to communicate. It doesn't scale — N VPCs need N*(N-1)/2 peering connections, and it's non-transitive. Transit Gateway is a managed hub — all VPCs connect to one TGW, which routes between them. Better for 5+ VPCs, multi-account architectures, VPN/Direct Connect integration, and centralized egress. TGW costs per attachment-hour and data processed.

**Q: How does CloudFront cache invalidation work, and when should you use it?**

CloudFront caches objects based on TTL. When you deploy new content to S3, the old version stays cached until TTL expires. Invalidations (`aws_cloudfront_invalidation` or `aws cloudfront create-invalidation`) tell edge locations to discard cached objects immediately. Cost: first 1,000 invalidation paths per month free, then $0.005/path. Better approach: version URLs (`/static/app-v2.js`) so old and new versions coexist without invalidation — TTL can be very long.

**Q: What is the difference between alias records and CNAME records in Route53?**

CNAMEs can't be at the zone apex (e.g., `example.com` itself — only subdomains). Alias records can be at the apex. Alias records resolve to the real IP inside Route53 (free for AWS resources like ALB, CloudFront, S3), support health-check-based routing, and don't add an extra DNS lookup hop. Always use alias records for AWS resources instead of CNAME.

---

## My notes
<!-- Write your observations after running the examples -->
