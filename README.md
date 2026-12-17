# Community Hub

A static HTML and CSS prototype for a community website, built as a three-person IICT course project. It gives visitors a shared navigation bar and footer across Home, News, Events, Discovery, Resources, and Contact.

![Community Hub home page](docs/community-hub-home.jpg)

## Run locally

With Python installed, open a terminal in the repository root and run:

```powershell
python -m http.server 8000 --bind 127.0.0.1 --directory project
```

Open [http://127.0.0.1:8000/home.html](http://127.0.0.1:8000/home.html). Serving from the `project` folder makes the root-relative News link work.

## Project scope

All six pages are reachable. The current version focuses on page navigation and layout. The individual pages still need their main content.
