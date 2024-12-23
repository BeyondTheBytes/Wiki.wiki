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

**Step 1)** Create a preview deployment on [Vercel](https://vercel.com/beyond-the-bytes/).

**Step 2)** Create a new branch from main in [Neon.db](https://console.neon.tech/app/projects).

**Step 3)** Change the environment variable on [Vercel](https://vercel.com/beyond-the-bytes/).

**Step 4)** Run the migrations in validation database.

**Step 5)** Access the preview deployment and validate the changes in the preview/validation environment with the PM.

**Step 6)** Deploy to production.

**Step 7)** Run the migrations in production database.

How to run with the deploy? Look at [this link](https://www.prisma.io/docs/orm/prisma-client/deployment/serverless/deploy-to-vercel).

**Step 8)** Clean up the old branches in [Neon.db](https://console.neon.tech/app/projects).

**Step 9)** Merge the code into `prod` branch.

<br />

### Migrations and Database Backup
When performing a migration or creating a temporary database backup, access the Neon account on the master branch and select `Create child branch`.

This will generate a new database with identical data and table structures as the original database.

<br />

### Log Setup
This is what you should do to create a LogGroup and Alarm in CloudWatch:
Look at [this link](https://drive.google.com/file/d/1ZvXk2mYZ5TbMZFIOB0KH-UPNTriSSUdC/view?usp=share_link).