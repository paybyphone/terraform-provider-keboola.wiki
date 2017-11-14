Welcome to the terraform-provider-keboola wiki!

#### `keboola_transformation_bucket`

A transformation bucket is an organisational grouping of transformations.

```

resource "keboola_transformation_bucket" "foo" {
  name              = "Foo"
  description       = "This is a Foo bucket."
}

```

#### `keboola_transformation`

```

resource "keboola_transformation" "bar" {
  bucket_id         = "${keboola_transformation_bucket.terraform_test_bucket.id}"
  name              = "Bar"
  description       = "This is a Bar transformation."
  backend           = "snowflake"
  type              = "simple"
}
