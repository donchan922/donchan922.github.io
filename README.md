# donchan922.github.io

## Requirement

- Hugo >= 0.112.4

## Update theme

```bash
rm -rf themes/PaperMod
# e.g. v7.0
git clone https://github.com/adityatelange/hugo-PaperMod themes/PaperMod --depth=1 --branch v7.0
```

## Add content

```bash
hugo new posts/my-first-post.md
hugo server -D
```

Access to http://localhost:1313/posts/my-first-post/

## Deploy

```bash
hugo --cleanDestinationDir
git add .
git commit -m "Update"
git push origin HEAD
```
