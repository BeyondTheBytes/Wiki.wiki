## Services and Platforms
- Vercel: Web Hosting;
- Neon: Database;
- AWS: CloudWatch (Logger), S3, and App Runner;

We are using the US East (N. Virginia or `us-east-1`) region, because it is significantly more cost-effective.

<br />

## Actions

<br />

### Deploy & Testing
Creating a successful product requires thorough testing. Follow these steps to ensure each deployment is completed safely:

**Step 1)** Create a preview deployment on Vercel.
This will automatically generate a testing branch in Neon.db for validation purposes.

**Step 2)** Access the preview deployment and validate the changes in the preview/validation environment with the PM.

**Step 3)** Deploy to production.
Occasionally, clean up old branches in [Neon.db](https://console.neon.tech/app/projects) to maintain organization.

<br />

### Migrations and Database Backup
When performing a migration or creating a temporary database backup, access the Neon account on the master branch and select `Create child branch`.

This will generate a new database with identical data and table structures as the original database.