Welcome to the EasyShop wiki!

https://polinar68.github.io/cli/

npm install --save @fortawesome/fontawesome-free

yarn add @fortawesome/fontawesome-free

[@fortawesome:registry]=(https://npm.fontawesome.com/
//npm.fontawesome.com/:_authToken=TOKEN)

npm install --save @fortawesome/fontawesome-pro

yarn add @fortawesome/fontawesome-pro

@fortawesome:registry=https://npm.fontawesome.com/
//npm.fontawesome.com/:_authToken=${FONTAWESOME_NPM_AUTH_TOKEN}

FONTAWESOME_NPM_AUTH_TOKEN=TOKEN npm install --save @fortawesome/fontawesome-pro

<head>
  <!-- Our project just needs Font Awesome solid + brand -->
  <script defer src="/your-path-to-fontawesome/js/brands.js"></script>
  <script defer src="/your-path-to-fontawesome/js/solid.js"></script>
  <script defer src="/your-path-to-fontawesome/js/fontawesome.js"></script>
</head>
<body>
  <i class="fas fa-user"></i> <!-- uses solid style -->
  <i class="fab fa-github-square"></i> <!-- uses brand style -->
</body>
