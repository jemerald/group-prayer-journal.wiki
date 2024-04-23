# Environment

Create `.env` file:

```bash
cp .env.example .env
```

## Database

Start local MYSQL server with `docker compose up -d --wait`

## Next Auth

1. Generate a random secret as per comment in the `.env` file and set it to `NEXTAUTH_SECRET`
1. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` to valid values in the developer. You can create your own in [Google developer console](https://console.cloud.google.com/apis/credentials), just make sure that the Authorized JavaScript origins and Authorized redirect URIs are configured correctly

   ![image](https://user-images.githubusercontent.com/9168432/204386698-92f150a4-6ade-45bf-9877-feeebbccc937.png)

## Unsplash (optional)

Set this to enable Journal cover photo feature

1. Register as a developer at [Unsplash](https://unsplash.com/developers)
1. Create an demo application (free)
1. Set UNSPLASH_ACCESS_KEY` to the access key of the demo application

# Making database schema changes

1. Update file `prisma\schema.prisma` with new data model
2. Stop dev server if it is running
3. Run `npx prisma db push` - this would push the data model changes to database, and generate TypeScript models
4. Restart dev server

## Deploy database schema changes

2 databases are hosted by Aiven - `devdb` and `proddb`

1. Login to https://console.aiven.io/ and copy the connection string (Service URI)
1. Update `DATABASE_URL` in .env file
1. Run `npx prisma db push`