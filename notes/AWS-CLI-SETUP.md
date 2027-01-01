aws --version	Check AWS CLI installation
aws login --profile practice	Authenticate using browser sign-in
aws sts get-caller-identity --profile practice	Verify current AWS identity
aws s3 ls --profile practice	List S3 buckets
aws s3api list-buckets --profile practice --region eu-north-1	List buckets using S3 API