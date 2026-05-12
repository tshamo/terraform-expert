# 09 - AWS Storage

S3, EBS, EFS, RDS, and ElastiCache.

---

## S3

```hcl
resource "aws_s3_bucket" "main" {
  bucket = "my-company-data-${var.environment}"

  lifecycle {
    prevent_destroy = true   # protect prod data
  }
}

resource "aws_s3_bucket_versioning" "main" {
  bucket = aws_s3_bucket.main.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "main" {
  bucket = aws_s3_bucket.main.id
  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.s3.arn
    }
    bucket_key_enabled = true   # reduces KMS calls, lowers cost
  }
}

resource "aws_s3_bucket_public_access_block" "main" {
  bucket                  = aws_s3_bucket.main.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_s3_bucket_lifecycle_configuration" "main" {
  bucket = aws_s3_bucket.main.id

  rule {
    id     = "archive-old-objects"
    status = "Enabled"

    transition {
      days          = 90
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 365
      storage_class = "GLACIER"
    }

    expiration {
      days = 2555   # 7 years
    }

    noncurrent_version_transition {
      noncurrent_days = 30
      storage_class   = "STANDARD_IA"
    }

    noncurrent_version_expiration {
      noncurrent_days = 90
    }
  }
}

# Bucket notification → SQS
resource "aws_s3_bucket_notification" "main" {
  bucket = aws_s3_bucket.main.id

  queue {
    queue_arn     = aws_sqs_queue.s3_events.arn
    events        = ["s3:ObjectCreated:*"]
    filter_prefix = "uploads/"
    filter_suffix = ".csv"
  }
}
```

### S3 Replication

```hcl
resource "aws_s3_bucket_replication_configuration" "main" {
  role   = aws_iam_role.replication.arn
  bucket = aws_s3_bucket.main.id

  rule {
    id     = "replicate-to-dr"
    status = "Enabled"

    filter {
      prefix = ""   # all objects
    }

    destination {
      bucket        = aws_s3_bucket.replica.arn
      storage_class = "STANDARD_IA"

      encryption_configuration {
        replica_kms_key_id = aws_kms_key.s3_dr.arn
      }
    }

    delete_marker_replication {
      status = "Enabled"
    }
  }
}
```

---

## RDS PostgreSQL

```hcl
resource "aws_db_subnet_group" "main" {
  name       = "main-db-subnet-group"
  subnet_ids = aws_subnet.private[*].id
}

resource "aws_db_parameter_group" "postgres14" {
  name   = "postgres14-custom"
  family = "postgres14"

  parameter {
    name  = "log_connections"
    value = "1"
  }

  parameter {
    name  = "log_disconnections"
    value = "1"
  }

  parameter {
    name  = "log_min_duration_statement"
    value = "1000"   # log queries slower than 1s
  }
}

resource "aws_db_instance" "main" {
  identifier = "prod-postgres"

  engine               = "postgres"
  engine_version       = "14.9"
  instance_class       = "db.r6g.xlarge"
  allocated_storage    = 100
  max_allocated_storage = 500   # autoscaling up to 500 GB
  storage_type         = "gp3"
  storage_encrypted    = true
  kms_key_id           = aws_kms_key.rds.arn

  db_name  = "appdb"
  username = "dbadmin"
  password = data.aws_secretsmanager_secret_version.db_password.secret_string

  db_subnet_group_name   = aws_db_subnet_group.main.name
  vpc_security_group_ids = [aws_security_group.rds.id]
  parameter_group_name   = aws_db_parameter_group.postgres14.name

  multi_az               = true
  publicly_accessible    = false
  deletion_protection    = true
  skip_final_snapshot    = false
  final_snapshot_identifier = "prod-postgres-final-snapshot"

  backup_retention_period = 35
  backup_window           = "03:00-04:00"
  maintenance_window      = "Mon:04:00-Mon:05:00"

  performance_insights_enabled          = true
  performance_insights_retention_period = 7

  enabled_cloudwatch_logs_exports = ["postgresql", "upgrade"]

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [password]   # password managed externally by rotation
  }
}
```

### RDS Aurora PostgreSQL

```hcl
resource "aws_rds_cluster" "main" {
  cluster_identifier      = "prod-aurora"
  engine                  = "aurora-postgresql"
  engine_version          = "15.4"
  database_name           = "appdb"
  master_username         = "dbadmin"
  master_password         = data.aws_secretsmanager_secret_version.db_password.secret_string

  db_subnet_group_name            = aws_db_subnet_group.main.name
  vpc_security_group_ids          = [aws_security_group.rds.id]
  db_cluster_parameter_group_name = aws_rds_cluster_parameter_group.main.name

  storage_encrypted = true
  kms_key_id        = aws_kms_key.rds.arn

  backup_retention_period = 35
  preferred_backup_window = "03:00-04:00"

  deletion_protection         = true
  skip_final_snapshot         = false
  final_snapshot_identifier   = "prod-aurora-final"

  enabled_cloudwatch_logs_exports = ["postgresql"]

  serverlessv2_scaling_configuration {
    min_capacity = 0.5
    max_capacity = 128
  }

  lifecycle {
    prevent_destroy = true
    ignore_changes  = [master_password]
  }
}

resource "aws_rds_cluster_instance" "main" {
  count              = 2
  identifier         = "prod-aurora-${count.index}"
  cluster_identifier = aws_rds_cluster.main.id
  instance_class     = "db.serverless"
  engine             = aws_rds_cluster.main.engine
  engine_version     = aws_rds_cluster.main.engine_version

  performance_insights_enabled = true
}
```

---

## ElastiCache Redis

```hcl
resource "aws_elasticache_replication_group" "main" {
  replication_group_id       = "prod-redis"
  description                = "Production Redis cluster"
  node_type                  = "cache.r7g.large"
  parameter_group_name       = "default.redis7"
  engine_version             = "7.0"
  port                       = 6379

  num_cache_clusters = 3   # 1 primary + 2 replicas

  subnet_group_name  = aws_elasticache_subnet_group.main.name
  security_group_ids = [aws_security_group.redis.id]

  at_rest_encryption_enabled  = true
  transit_encryption_enabled  = true
  auth_token                  = data.aws_secretsmanager_secret_version.redis_token.secret_string

  automatic_failover_enabled  = true
  multi_az_enabled            = true

  snapshot_retention_limit = 7
  snapshot_window          = "03:00-04:00"

  log_delivery_configuration {
    destination      = aws_cloudwatch_log_group.redis.name
    destination_type = "cloudwatch-logs"
    log_format       = "text"
    log_type         = "slow-log"
  }
}

resource "aws_elasticache_subnet_group" "main" {
  name       = "prod-redis-subnet-group"
  subnet_ids = aws_subnet.private[*].id
}
```

---

## Interview questions

**Q: What S3 storage classes are available and how do you choose?**

- `STANDARD`: Frequently accessed data, low latency, most expensive per GB
- `STANDARD_IA`: Infrequent access (< monthly), lower storage cost, retrieval fee
- `GLACIER_INSTANT_RETRIEVAL`: Archive with millisecond retrieval, accessed < quarterly
- `GLACIER_FLEXIBLE_RETRIEVAL`: Archive, 1-12 hour retrieval, cheapest long-term
- `GLACIER_DEEP_ARCHIVE`: Lowest cost, 12-48 hour retrieval — true cold archive

Use lifecycle rules to transition automatically. Don't over-engineer — S3 Intelligent-Tiering moves objects automatically if you're unsure of access patterns.

**Q: What is the difference between RDS Multi-AZ and Read Replicas?**

Multi-AZ: synchronous replication to a standby in another AZ. Standby is not accessible for reads. Purpose: HA and automated failover (~60-120 seconds). Transparent to application (same endpoint). Read Replicas: asynchronous replication to one or more replicas (can be cross-region). Replicas ARE accessible for reads — offload read traffic from primary. Purpose: read scaling and cross-region disaster recovery. Not for HA — replicas lag behind primary.

**Q: Why enable `bucket_key_enabled` for S3 SSE-KMS?**

Without bucket keys, every S3 object request makes a separate KMS API call (PutObject, GetObject each hit KMS). At scale (millions of requests), this creates high KMS costs and can hit KMS API rate limits. With bucket keys enabled, S3 generates a bucket-level data key encrypted by KMS, and uses that for individual objects — reducing KMS API calls by up to 99% for buckets with high request rates.

---

## My notes
<!-- Write your observations after running the examples -->
