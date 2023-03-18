# Environment

Create `.env` file:

```bash
cp .env.example .env
```

## Database

You can either setup a local MYSQL server, or connect to database instance on PlanetScale

1. Install PlanetScale CLI https://github.com/planetscale/cli#windows
1. Use the CLI as a database proxy: https://planetscale.com/docs/tutorials/connect-any-application#option-2-connect-using-the-planetscale-proxy
   ```sh
   pscale auth login
   pscale connect gppj
   ```
1. Configure `DATABASE_URL='mysql://root@127.0.0.1:3306/gppj'`

## Next Auth

1. Generate a random secret as per comment in the `.env` file and set it to `NEXTAUTH_SECRET`
1. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` to valid values in the developer. You can create your own in [Google developer console](https://console.cloud.google.com/apis/credentials), just make sure that the Authorized JavaScript origins and Authorized redirect URIs are configured correctly
   ![image](https://user-images.githubusercontent.com/9168432/204386698-92f150a4-6ade-45bf-9877-feeebbccc937.png)

## Unsplash

1. Register as a developer at [Unsplash](https://unsplash.com/developers)
1. Create an demo application (free)
1. Set UNSPLASH_ACCESS_KEY` to the access key of the demo application

# Making database schema changes

1. Update file `prisma\schema.prisma` with new data model
2. Stop dev server if it is running
3. Run `npx prisma db push` - this would push the data model changes to database, and generate TypeScript models
4. Restart dev server