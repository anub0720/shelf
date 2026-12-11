NO-USERNAME / NO-REPOSITORY-CONFIG GITHUB PAGES BOOKSHELF

You were right: index.html and src/ are in the same repository, so there is no
need to type your GitHub username or repository name into the code.

This version infers the owner and repository from the standard GitHub Pages URL:
  https://USERNAME.github.io/REPOSITORY/
It also detects the repository's default branch through the GitHub API.

SETUP
1. Put index.html in the repository root.
2. Put all PDFs directly inside a folder named src/.
3. Enable GitHub Pages in Settings > Pages.
4. Open the published https://USERNAME.github.io/REPOSITORY/ URL.

ADDING BOOKS
Upload any new PDF directly into src/, commit/push, and refresh the website.
No books.json and no changes to index.html are needed.

NOTES
- The repository must be public so the unauthenticated GitHub API can list src/.
- This automatic URL detection is for standard github.io Pages URLs.
  If you use a custom domain, the domain does not reveal which GitHub repository
  it came from; a repository identifier would need to be configured separately.
- PDFs should be directly inside src/, not nested in subfolders.
- PDF files in a public repository are publicly accessible.
