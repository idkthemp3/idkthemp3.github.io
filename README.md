# idkthemp3 website

## Put it online (GitHub Pages, free)
1. Create a free account at github.com, then click New repository. Name it `idkthemp3` (or `yourusername.github.io` for a shorter address). Make it Public.
2. In the repository, click Add file > Upload files, drag in everything from this folder (index.html, posts.json, images, posts) and click Commit.
3. Go to Settings > Pages. Under Branch choose `main` and folder `/ (root)`, then Save.
4. After a minute your site is live at https://yourusername.github.io/idkthemp3/

## Add a new song and blog post
1. Open the `images` folder in your repository, click Add file > Upload files, and upload the cover image.
2. Open the `posts` folder, click Add file > Create new file. Name it like `my-song-name.txt` (lowercase letters, numbers and dashes only). Copy the layout from `posts/_template.txt`, write your post, and commit.
3. Open `posts.json`, click the pencil icon, and add the file name to the list, e.g. `["my-song-name.txt"]`. For several posts: `["newer-song.txt", "my-song-name.txt"]`. Commit.
The site updates within a minute or two. Posts are sorted by the `date:` line, newest first.
