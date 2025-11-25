cat > README.md <<'EOF'
# Sneha's Shop — sneha-ecommerce-website

A demo ecommerce website customized by **Sneha Singam**.

**Contact:** snehasingam773@gmail.com

## About
This project is adapted from an open-source ecommerce demo and customized for learning and personal use.

## Demo Images
![Desktop Demo](./website-demo-image/desktop.png)
![Mobile Demo](./website-demo-image/mobile.png)




## Run locally
(Example — adapt to the project's stack)
1. npm install
2. npm run dev
3. Open http://localhost:3000
EOF

# update <title> in index.html
sed -i '' -e "s#<title>[^<]*</title>#<title>${NEW_TITLE}</title>#g" index.html

# update og:title or author meta if present (no-op if not present)
grep -Il "og:title" index.html >/dev/null && sed -i '' -e "s#<meta property=\"og:title\" content=\"[^\"]*\"#<meta property=\"og:title\" content=\"${NEW_TITLE}\"#g" index.html
grep -Il "name=\"author\"" index.html >/dev/null && sed -i '' -e "s#<meta name=\"author\" content=\"[^\"]*\"#<meta name=\"author\" content=\"${NEW_AUTHOR}\"#g" index.html

# stage and commit
git add README.md index.html
git commit -m "docs: update README and index title for Sneha's Shop"
