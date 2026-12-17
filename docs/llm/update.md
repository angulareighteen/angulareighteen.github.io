Thu Dec 17 03:20:01 AM EST 2026

# angulareighteen


This project is live at [https://angulareighteen.github.io](https://angulareighteen.github.io "colorado!") thanks to Firebase.

CI Status: 

[![Deploy to Firebase Hosting on merge](https://github.com/angulareighteen/angulareighteen.github.io/actions/workflows/firebase-hosting-merge.yml/badge.svg)](https://github.com/angulareighteen/angulareighteen.github.io/actions/workflows/firebase-hosting-merge.yml)

```bash
System Memory
               total        used        free      shared  buff/cache   available
Mem:           3.7Gi       898Mi       1.2Gi        80Mi       2.0Gi       2.9Gi
Swap:          975Mi       345Mi       630Mi
System Storage
860M	.
```
```bash
yarn run v1.22.22
$ ng version

     _                      _                 ____ _     ___
    / \   _ __   __ _ _   _| | __ _ _ __     / ___| |   |_ _|
   / △ \ | '_ \ / _` | | | | |/ _` | '__|   | |   | |    | |
  / ___ \| | | | (_| | |_| | | (_| | |      | |___| |___ | |
 /_/   \_\_| |_|\__, |\__,_|_|\__,_|_|       \____|_____|___|
                |___/
    

Angular CLI       : 22.3.2
Angular           : 22.3.3
Node.js           : 26.15.0
Package Manager   : yarn 1.22.22
Operating System  : linux x64

┌───────────────────────────┬───────────────────┬───────────────────┐
│ Package                   │ Installed Version │ Requested Version │
├───────────────────────────┼───────────────────┼───────────────────┤
│ @angular/animations       │ 22.3.3            │ ^22.3.3           │
│ @angular/build            │ 22.3.2            │ ^22.3.2           │
│ @angular/cdk              │ 22.3.4            │ ^22.3.4           │
│ @angular/cli              │ 22.3.2            │ ^22.3.2           │
│ @angular/common           │ 22.3.3            │ ^22.3.3           │
│ @angular/compiler         │ 22.3.3            │ ^22.3.3           │
│ @angular/compiler-cli     │ 22.3.3            │ ^22.3.3           │
│ @angular/core             │ 22.3.3            │ ^22.3.3           │
│ @angular/forms            │ 22.3.3            │ ^22.3.3           │
│ @angular/material         │ 22.3.4            │ ^22.3.4           │
│ @angular/platform-browser │ 22.3.3            │ ^22.3.3           │
│ @angular/router           │ 22.3.3            │ ^22.3.3           │
│ @angular/service-worker   │ 22.3.3            │ ^22.3.3           │
│ rxjs                      │ 7.8.2             │ ~7.8.0            │
│ typescript                │ 6.0.3             │ ~6.0.2            │
│ vitest                    │ 4.1.9             │ ^4.0.8            │
└───────────────────────────┴───────────────────┴───────────────────┘
Done in 0.66s.
yarn install v1.22.22
[1/4] Resolving packages...
success Already up-to-date.
Done in 0.33s.
```
```bash
Browserslist: caniuse-lite is outdated. Please run:
  npx update-browserslist-db@latest
  Why you should do it regularly: https://github.com/browserslist/update-db#readme
Registry latest:         1.0.30001835
Installed version:       1.0.30001834
Removing old caniuse-lite from lock file
Installing new caniuse-lite version
$ yarn add -W caniuse-lite baseline-browser-mapping
warning " > express-rate-limit@8.5.2" has unmet peer dependency "express@>= 4.11".
warning "@angular/build > @oxc-parser/binding-wasm32-wasi > @napi-rs/wasm-runtime@1.2.7" has incorrect peer dependency "@emnapi/core@^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3".
warning "@angular/build > @oxc-parser/binding-wasm32-wasi > @napi-rs/wasm-runtime@1.2.7" has incorrect peer dependency "@emnapi/runtime@^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3".
warning " > vitest@4.1.9" has unmet peer dependency "vite@^6.0.0 || ^7.0.0 || ^8.0.0".
warning "baseline-browser-mapping" is already in "devDependencies". Please remove existing entry first before adding it to "dependencies".
Cleaning package.json dependencies from caniuse-lite
$ yarn remove -W caniuse-lite baseline-browser-mapping
warning " > express-rate-limit@8.5.2" has unmet peer dependency "express@>= 4.11".
warning "@angular/build > @oxc-parser/binding-wasm32-wasi > @napi-rs/wasm-runtime@1.2.7" has incorrect peer dependency "@emnapi/core@^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3".
warning "@angular/build > @oxc-parser/binding-wasm32-wasi > @napi-rs/wasm-runtime@1.2.7" has incorrect peer dependency "@emnapi/runtime@^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3".
warning " > vitest@4.1.9" has unmet peer dependency "vite@^6.0.0 || ^7.0.0 || ^8.0.0".
caniuse-lite has been successfully updated

No target browser changes
yarn add v1.22.22
[1/4] Resolving packages...
[2/4] Fetching packages...
[3/4] Linking dependencies...
warning " > express-rate-limit@8.5.2" has unmet peer dependency "express@>= 4.11".
warning "@angular/build > @oxc-parser/binding-wasm32-wasi > @napi-rs/wasm-runtime@1.2.7" has incorrect peer dependency "@emnapi/core@^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3".
warning "@angular/build > @oxc-parser/binding-wasm32-wasi > @napi-rs/wasm-runtime@1.2.7" has incorrect peer dependency "@emnapi/runtime@^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3".
warning " > vitest@4.1.9" has unmet peer dependency "vite@^6.0.0 || ^7.0.0 || ^8.0.0".
[4/4] Building fresh packages...
success Saved lockfile.
success Saved 1 new dependency.
info Direct dependencies
└─ baseline-browser-mapping@2.11.44
info All dependencies
└─ baseline-browser-mapping@2.11.44
Done in 2.74s.
```
```bash
yarn run v1.22.22
$ ng build --configuration production
❯ Building...
✔ Building...
Initial chunk files | Names                    |  Raw size | Estimated transfer size
main-Z7CH7MZZ.js    | main                     | 497.22 kB |               122.42 kB
styles-AX2II72J.css | styles                   |   8.05 kB |                 1.31 kB

                    | Initial total            | 505.27 kB |               123.73 kB

Lazy chunk files    | Names                    |  Raw size | Estimated transfer size
chunk-Dsk39kaj.js   | browser                  |  69.30 kB |                17.87 kB
chunk-C38xsogA.js   | quiz-component           |  43.20 kB |                10.29 kB
chunk-B-OHoWrY.js   | -                        |  23.32 kB |                 5.41 kB
chunk--MPoYBfS.js   | key-industries-component |   3.76 kB |                 1.17 kB
chunk-xYSDqCZT.js   | news-component           |   3.30 kB |                 1.40 kB
chunk-bKMYX7np.js   | home-component           |   1.15 kB |               529 bytes
chunk-DXS_eXpn.js   | playground-component     | 456 bytes |               456 bytes
chunk-B3uYc6Vm.js   | loader-io-component      | 305 bytes |               305 bytes

Application bundle generation complete. [5.439 seconds] - 2026-12-17T08:20:37.049Z

Output location: /home/kushal/src/angular/angulareighteen.github.io/public

Done in 6.81s.
```
Thu Dec 17 03:20:47 AM EST 2026
yarn version v1.22.22
info Current version: 2.0.2841
info New version: 2.0.2842
Done in 0.08s.
