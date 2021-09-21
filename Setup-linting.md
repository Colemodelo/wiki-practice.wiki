## Prettier
- [ ] Install Prettier extension
- [ ] Press ```CTRL + ,``` to open VSC settings and search for Prettier  
    - [ ] Set ```format on save: true```  
    - [ ] Check off ```Prettier: require config```
- [ ] Type into the terminal ```npm install -D prettier```
- [ ] Create a new file ```.prettierrc``` and put an empty object into it `{}`
- [ ] In package.json, create a script called ```"format": prettier --write \"src```

## ESLint  
- [ ] Install ESLint extension  
- [ ] ```npm install -D eslint eslint-config-prettier```
- [ ] Create a ```.eslintrc.json``` file 
<details>
   <summary>Put the following code into ```.eslintrc.json```</summary>
</details>