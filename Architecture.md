Based on the Angular recommended nest practices:
```
|-- app
    |-- modules
        |-- home
            |-- [+] components
            |-- home-routing.module.ts
            |-- home.module.ts
    |-- core
        |-- [+] authentication
        |-- [+] guards
        |-- [+] interceptors
        |-- [+] services
        |-- core.module.ts
        |-- index.ts
|-- assets
    |-- scss
        |-- [+] components
        |-- [+] utils
        |-- [+] variables
        |-- [+] mixins
        |-- [+] theme
        |-- [+] _shame.sccss
        |-- [+] core-styles.scss

```