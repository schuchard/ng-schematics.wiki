**ng-tools** is a monorepo made up of `/packages/*` that are [independently](https://github.com/lerna/lerna#independent-mode) managed with [lerna](https://github.com/lerna/lerna). Meaning that packages will be published 
- only if they have changed since the last release
- with different versions based on their respective changes.

## Publishing to NPM
Publishing is handled by [lerna publish](https://github.com/lerna/lerna/tree/master/commands/publish#lernapublish)

```bash
npm run publish
```

- build all packages
- determine which packages have changed
- select the version for each changed package and publish to npm