I am setting up OICD with AWS to avoid having to store long-lived secrets in the repo.

https://docs.github.com/en/actions/deployment/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services

The ARN of the role that is set up with the GitHub identity provider is stored as the `OICD_AWS_ROLE_TO_ASSUME` variable.