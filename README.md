# Docker EC2 Assessment

A comprehensive assessment project demonstrating Docker containerization and deployment on Amazon EC2 instances.

## Overview

This project showcases the deployment of containerized applications on AWS EC2 infrastructure, including best practices for Docker configuration, security, and scalability.

## Prerequisites

- AWS Account with appropriate permissions
- Docker installed locally
- AWS CLI configured
- SSH key pair for EC2 access
- Basic knowledge of Docker and AWS services

## Project Structure

```
docker-ec2-assessment/
├── README.md
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── scripts/
│   ├── deploy.sh
│   ├── setup-ec2.sh
│   └── cleanup.sh
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── src/
│   └── app/
└── docs/
    └── deployment-guide.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd docker-ec2-assessment
```

### 2. Configure AWS Credentials

```bash
aws configure
```

### 3. Set Environment Variables

```bash
export AWS_REGION=us-west-2
export KEY_PAIR_NAME=your-key-pair
export SECURITY_GROUP_ID=your-security-group
```

## Local Development

### Build Docker Image

```bash
docker build -t docker-ec2-assessment ./docker
```

### Run Locally

```bash
docker-compose up -d
```

### Access Application

Open your browser and navigate to `http://localhost:8080`

## EC2 Deployment

### Option 1: Manual Deployment

1. **Launch EC2 Instance**
```bash
aws ec2 run-instances \
  --image-id ami-0c02fb55956c7d316 \
  --count 1 \
  --instance-type t3.micro \
  --key-name $KEY_PAIR_NAME \
  --security-group-ids $SECURITY_GROUP_ID
```

2. **Setup EC2 Instance**
```bash
chmod +x scripts/setup-ec2.sh
./scripts/setup-ec2.sh
```

3. **Deploy Application**
```bash
chmod +x scripts/deploy.sh
./scripts/deploy.sh
```

### Option 2: Terraform Deployment

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

## Features

- ✅ Containerized application with Docker
- ✅ Multi-stage Docker builds for optimization
- ✅ Docker Compose for local development
- ✅ Automated EC2 provisioning
- ✅ Security best practices implementation
- ✅ Health checks and monitoring
- ✅ Auto-scaling configuration
- ✅ Load balancer integration

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Load Balancer │────│   EC2 Instance  │────│   Docker App    │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
    ┌─────────┐            ┌─────────┐            ┌─────────┐
    │   WAF   │            │Security │            │ Health  │
    │         │            │ Groups  │            │ Checks  │
    └─────────┘            └─────────┘            └─────────┘
```

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `APP_PORT` | Application port | `8080` |
| `NODE_ENV` | Environment mode | `production` |
| `AWS_REGION` | AWS deployment region | `us-west-2` |
| `INSTANCE_TYPE` | EC2 instance type | `t3.micro` |

### Docker Configuration

The application uses a multi-stage Dockerfile for optimized builds:

- **Build stage**: Compiles and builds the application
- **Production stage**: Minimal runtime environment

## Monitoring and Logging

- CloudWatch integration for metrics and logs
- Health check endpoints
- Application performance monitoring
- Error tracking and alerting

## Security

- Security groups with minimal required access
- IAM roles with least privilege principle
- SSL/TLS encryption in transit
- Container security scanning
- Regular security updates

## Testing

### Run Tests Locally

```bash
docker run --rm docker-ec2-assessment npm test
```

### Integration Tests

```bash
./scripts/run-integration-tests.sh
```

## Troubleshooting

### Common Issues

1. **Connection Timeout**
   - Check security group rules
   - Verify EC2 instance status
   - Confirm application is running

2. **Docker Build Fails**
   - Check Dockerfile syntax
   - Verify base image availability
   - Review build logs

3. **Deployment Issues**
   - Validate AWS credentials
   - Check IAM permissions
   - Review CloudFormation/Terraform logs

### Logs

```bash
# View application logs
docker logs <container-id>

# View EC2 system logs
sudo journalctl -u docker
```

## Performance Optimization

- Multi-stage Docker builds
- Image layer caching
- Resource optimization
- Auto-scaling policies
- CDN integration

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## Cleanup

### Remove Local Resources

```bash
docker-compose down
docker rmi docker-ec2-assessment
```

### Remove AWS Resources

```bash
./scripts/cleanup.sh
```

Or with Terraform:

```bash
cd terraform
terraform destroy
```

## Cost Optimization

- Use appropriate instance types
- Implement auto-scaling
- Schedule non-production instances
- Monitor and optimize resource usage

## Support

For questions and support:
- Create an issue in the repository
- Check the documentation in `/docs`
- Review AWS documentation for EC2 and Docker

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- AWS Documentation
- Docker Best Practices
- Community contributions

---

**Note**: This is an assessment project for demonstrating Docker and EC2 deployment skills. Ensure you understand AWS pricing before deploying resources.