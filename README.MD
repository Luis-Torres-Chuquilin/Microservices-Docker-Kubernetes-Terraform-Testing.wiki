<!-- @format -->

# ENVIRONMENT VARIABLE

Set the PORT number:
export PORT=3000

npm install --only=production

# Modules for Production

npm install --save express

# Modules for Development

npm install --save-dev nodemon

script:
"start:dev": "nodemon index.js"

npm run start:dev
