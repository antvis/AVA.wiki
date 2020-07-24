## Package Management

AVA contains multiple [npm packages](https://docs.npmjs.com/about-packages-and-modules#about-packages). We use [lerna](https://lerna.js.org/) to manage all these packages.

All the packages would be placed in the `packages/` folder.

So far, we have three "tools" and they contain five packages in total:

```
├── packages
    ├── chart-advisor      # package: @antv/chart-advisor
    ├── knowledge          # package: @antv/knowledge
    └── datawizard         # package set
        ├── analyzer           # package: @antv/dw-analyzer
        ├── random             # package: @antv/dw-random
        └── transform          # package: @antv/dw-transform
```