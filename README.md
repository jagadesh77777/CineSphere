# CineSphere

CineSphere is a static movie discovery website. Browse popular and upcoming movies, explore selections from Tollywood, Hollywood, and Bollywood, read movie reviews, and view sample box-office information.

## Features

- Movie listings with posters, genres, and ratings
- Separate pages for reviews, bookings, box-office information, and the project overview
- Responsive movie grids styled with CSS
- Box-office chart powered by Chart.js via CDN

> **Note:** This is a front-end demonstration. The booking buttons do not connect to a ticketing service or process reservations.

## Pages

| Page | File |
| --- | --- |
| Home and movie listings | `index.html` |
| Reviews | `reviews.html` |
| Bookings demo | `booking.html` |
| Box-office information | `boxoffice.html` |
| About CineSphere | `about.html` |

## Run locally

No build step or package installation is required. Open `index.html` in a browser, or serve the project folder with a local web server. For example, if Python is installed:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project structure

```text
CineSphere/
├── index.html
├── reviews.html
├── booking.html
├── boxoffice.html
├── about.html
├── style/
│   └── style.css
└── images/
    └── movie poster images
```

Keep the page files, stylesheet, and `images` folder together so the site's relative asset links continue to work.

## Deploy with GitHub Pages

1. Push the project files to a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the branch containing the site and the `/ (root)` folder, then save.
5. Once deployment finishes, open the URL shown in the Pages settings.

## Technologies

- HTML
- CSS
- Chart.js (loaded from jsDelivr on the box-office page)
