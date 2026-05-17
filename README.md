# Deadhead Ahead - Static Site Generator

This is a static site generator built in Python. It converts Markdown files into a full HTML website.

## How to Run

To generate the site, run the main script from the root directory:
```
./main.sh 
```

## Features

> Converts .md to HTML using base template
> Recursively copies all static assets (images, CSS)
> Handles nested directory structures for more complex sites
> base_url variable ensures pages work regardless where site is hosted

## Directory Structure

/content -- place .md files here
/static -- place images and CSS here
/public -- where generated HTML live (do not edit manually)
/template.html -- base HTML layout for site

