<p align="center">
    Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Translating-SquadCalc">Translating SquadCalc</a>.
    ➡️
    <br><br>
</p>

Want to fork, clone, contribute ? Here's a quick overview.

## Clone and install

```
git clone https://github.com/sh4rkman/SquadCalc.git
cd SquadCalc
npm ci
```

## Running in local

### Running a development server

The folowing npm script will launch squadcalc in watch-mode : you can code and test at the same time.
```
npm run start
```
### Bundling for production

The folowing scripts will build a production-ready bundle in the `/dist/` folder , see [bellow](https://github.com/sh4rkman/SquadCalc/wiki/Installation-%26-Code-tour/#bundler).
```
npm run build:dev
npm run build:prod
```


## Quick code tour

### Structure

Most of the active code source is located in the `src` folder, `public` only contains .webp map file and translations.

![image](https://github.com/user-attachments/assets/2dc3815f-86ac-4729-92dd-34bfe727afad)

### Bundler

Squadcalc is using Webpack as a code bundler: using `build:prod`, `build:dev` will launch webpack and create a ready-for-production bundle inside a `dist` folder that can be deployed and fed to any web server instance of your own. **Squadcalc doesn't include a web server** : you'll have to use your own nginx/lighthttpd/appache instance. Just point it to the `dist` folder.

The only difference between `build:dev` and `build:prod` is that the final bundle will contain a robot.txt file that respectively disallow/allow indexing. Usefull for preprod/testing environnement like https://dev.squadcalc.app. (see: 

![image](https://github.com/user-attachments/assets/561f7e62-e239-4e0d-b6de-a5c22be40253)


If you want to understand or edit webpack, jump into `/config/` and play with `webpack.*.js` files

![image](https://github.com/user-attachments/assets/7ca890d8-c53c-4cb4-8c34-3face115f9a8)

<p align="center">
    <br>
    Next: <a href="https://github.com/sh4rkman/SquadCalc/wiki/Translating-SquadCalc">Translating SquadCalc</a>.
    ➡️
</p>