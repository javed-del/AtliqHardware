name: Deploy Python Files to S3

on:
  push:
    branches:
      - master   # change if your branch is different

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v3

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1   # change if needed

      - name: Upload .py files to S3
        run: |
          aws s3 cp . s3://atliq-hardwares/scripts/\
            --recursive \
            --exclude "*" \
            --include "*.py"