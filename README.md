# [zsonline.ch](https://www.zsonline.ch/)

Website of Zürcher Studierendenzeitung, the independent student newspaper for the University of Zurich and ETH Zurich.

The website is built with [Craft CMS](https://craftcms.com/). The [Craft documentation](https://craftcms.com/docs/) explains how the CMS works and how the repository is structured.

## Installing Locally

The local setup uses [DDEV](https://ddev.readthedocs.io/en/stable/). Install it first and open a terminal in the project directory.

1. Start the containers:

   ```bash
   ddev start
   ```

2. Create a `.env` file from the example file:

   ```bash
   cp .env.example.dev .env
   ```

3. Install the PHP dependencies:

   ```bash
   ddev composer install
   ```

4. Set up the database. To work with real content, restore a snapshot of the production database:

   ```bash
   ddev craft db/restore ./snapshot.sql
   ```

   To start with an empty site instead, install Craft CMS. When it asks for the site name, site URL and site language, keep the default values:

   ```bash
   ddev craft install
   ```

5. Run `git status`. If the previous step changed any files in `config/`, revert them:

   ```bash
   git checkout -- config
   ```

6. Apply pending migrations and the project configuration:

   ```bash
   ddev craft up
   ```

The control panel is now at [https://zs.ddev.site/admin/](https://zs.ddev.site/admin/).

## Developing Locally

1. Install the Node.js dependencies:

   ```bash
   ddev npm install
   ```

2. Start the development server. It updates the page when you change styles, scripts or templates:

   ```bash
   ddev npm run dev
   ```

3. When you are done, build the assets:

   ```bash
   ddev npm run build
   ```

   Commit the files in `web/dist/`. The production server does not build assets itself.

## Setting Up Production

The server must run Apache or LiteSpeed, because the website relies on `web/.htaccess`.

1. Clone the repository to the server. Point the web server's document root to the `web/` directory.

2. Create a `.env` file from the example file:

   ```bash
   cp .env.example.production .env
   ```

   Add the license keys from the [Craft Console](https://console.craftcms.com/).

3. Install the PHP dependencies:

   ```bash
   composer install --no-dev
   ```

4. Restore a database snapshot:

   ```bash
   php craft db/restore ./snapshot.sql
   ```

   Copy the assets into their directories by hand, for example `web/assets/images/`.

5. Apply pending migrations and the project configuration:

   ```bash
   php craft up
   ```

## Updating Production

1. Pull the latest changes:

   ```bash
   git pull
   ```

2. Install the PHP dependencies:

   ```bash
   composer install --no-dev
   ```

3. Apply pending migrations and the project configuration:

   ```bash
   php craft up
   ```

4. Clear the caches:

   ```bash
   php craft clear-caches/all
   ```
