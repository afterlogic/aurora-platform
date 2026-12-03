# Aurora Platform

Aurora Platform is an open-source solution for creation collaboration web apps, such as your own cloud storage, webmail client, calendar, hepdesk application or all at once. The application can be accessed from web browser or by standalone clients. For example, File Storage can be accessed using native clients for Windows, iOS and Android operating systems. You can use even third-party WebDAV clients.

## Product repositories

These products are built on Aurora Platform. When preparing a release, update `CHANGELOG.txt` in each affected product repository with the changes that apply to that product.

- [Aurora Corporate](https://github.com/afterlogic/aurora-corporate-8)
- [Aurora Corporate MTA](https://github.com/afterlogic/aurora-corporate-mta-8)
- [Aurora Files](https://github.com/afterlogic/aurora-files)
- [WebMail Pro](https://github.com/afterlogic/webmail-pro-8)
- [WebMail Pro MTA](https://github.com/afterlogic/webmail-pro-mta-8)
- [WebMail Lite](https://github.com/afterlogic/webmail-lite-8)

## Installation instructions

During installation process you will need:
* [Git](https://git-scm.com/downloads)
* [Composer](https://getcomposer.org/download/)
* [Node.js + NPM](https://nodejs.org/en/)
    
    **Note!** npm 7.0 or later is required

1. Clone of Aurora Platform into your installation root directory
`git clone https://github.com/afterlogic/aurora-platform.git INSTALL_DIR_NAME`

2. Download `composer.phar` from `https://getcomposer.org/composer.phar`

3. Run composer installation process by running the following from command line:
    ```bash
    php composer.phar install
    ```

    **NB:** It is strongly advised to run composer as non-root user. Otherwise, third-party scripts will be run with root permissions and composer issues a warning that it's not safe. We recommend running the script as the same user web server runs under.

4. Next, you need to build static files for the current module set.
      First of all, install all npm dependencies via
      ```bash
      npm install --include=dev
      ```
      then install the dependencies required for adminpanel to work 
      ```bash
      cd modules/AdminPanelWebclient/vue
      npm install
      npm install -g @quasar/cli
      ```
	  or you can execute all the actions mentioned above by using the following command
	  ```
	  chmod +x builder.sh
	  ./builder.sh -t npm
	  ```

5. Now you can build static files. Run the following commands in main directory
      ```bash
	  npm run styles:build --themes=Default,DefaultDark,DeepForest,Funny,Sand
      npm run js:build
	  npm run js:min
      ```
      and build adminpanel 
      ```bash
      cd modules/AdminPanelWebclient/vue
      npm run build-production
      ```
	  or use all-in-one command
	  ```
	  ./builder.sh -t build
	  ```
  
7. Now you are ready to open a URL pointing to the installation directory in your favorite web browser.

8. Upon installing the product, you'll need to configure your installation. Use instruction from any product of Aurora family, for example, [configuration of Aurora Files](https://afterlogic.com/docs/aurora-files/configuration).


**IMPORTANT:**

1. Make sure data directory is writable by web server. For example:
    ```bash
    chown -R www-data:www-data /var/www/aurora/data
    ```

2. It is strongly recommended to runs the product under **https**. If you run it under **http**, the majority of features will still be available, but some functionality aspects, such as authentication with Google account, won't work.

To enable automatic redirect from **http** to **https**, set **RedirectToHttps** to **On** in **data/settings/config.json** file.

**Protecting data directory**

All configuration files of the application and user data are stored in data directory, so it's important to [protect data directory](https://afterlogic.com/docs/aurora-files/security/protecting-data-directory) to make sure that users cannot access that directory over the Internet directly.

## E2E tests

Desktop and mobile end-to-end tests (Playwright) are started from the installation root with an interactive launcher:

```bash
npm run test:e2e:tui
```

Pick the suite (desktop / mobile), the installation to test against, modules, browsers and the mode: run, run and email the report, or open Playwright UI. A suite that is not set up yet is shown as unavailable together with what is missing.

Setup (Playwright browsers, `.env.e2e`, test accounts, email reports) is described in:

* Desktop: [modules/CoreWebclient/test/e2e/README.md](modules/CoreWebclient/test/e2e/README.md)
* Mobile: [modules/CoreMobileWebclient/vue-mobile/test/e2e/README.md](modules/CoreMobileWebclient/vue-mobile/test/e2e/README.md)
