# Mettre à jour la base d'exercices

``rsync -av ../Exercices/src/ static/content/latex/ && node src/script/convertTex2JsonV2.js static/content/latex static/content/json2 --update && node src/script/generate-exercises.js
``