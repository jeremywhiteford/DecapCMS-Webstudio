# content

Decap CMS stores site content here as Markdown files with YAML front matter.
Each subfolder is one CMS collection. The collections are set in `public/admin/config.yml`.

Git ignores all files in this folder except this README and the `.gitkeep` files.
Add content through the CMS at `/admin`.
If a collection folder is empty, `npm run build` makes one sample file in it.

## blog

The "Blog" collection. Each file is one post.
`npm run build` reads these files and writes the JSON API in `public/api/` and `public/blog/`.

Fields: `title`, `slug`, `excerpt`, `feature_image`, `html_content`, `published_at`, `category`, `tags`, `author`.
The `category`, `tags`, and `author` fields hold slugs from the other collections.

## authors

The "Authors" collection. Each file is one author that a post can name.

Fields: `name`, `slug`, `image_url`, `website`, `twitter`, `bio`.

## categories

The "Categories" collection. Each file is one category. A post can have one category.

Fields: `name`, `slug`.

## tags

The "Tags" collection. Each file is one tag. A post can have many tags.

Fields: `name`, `slug`.
