# MealMap

MealMap is a React progressive web app for keeping personal restaurant records. It helps users remember where they ate, what they ordered and how much they spent.

[Open MealMap](https://mealmap-ab2.pages.dev/)  
[GitHub repository](https://github.com/JohnsonGao27/mealmap)

The public version is hosted on Cloudflare Pages.

## Features

- Create, view, edit and delete restaurant records.
- Save the restaurant name, visit date, rating, spending per person in GBP, recommended dishes and a review.
- Take a meal photo with the camera or choose an existing image.
- Resize photos to a maximum of 900 pixels on their longest edge and save them as JPEG.
- Attach the current location to a visit and display saved locations on a map.
- Keep records and photos on the device using IndexedDB.

## Run locally

Install Node.js 22.12 or newer, with npm.

```sh
git clone https://github.com/JohnsonGao27/mealmap.git
cd mealmap
npm ci
npm run dev
```

Open the local URL printed in the terminal. Camera and location access require HTTPS or localhost, together with the user's permission.

## Production build

```sh
npm run build
npm run preview
```

Vite writes the production files to `dist`. The production build includes a service worker for caching the app files. Open the preview online before testing offline behaviour. See the verification results below for the hosted version's offline limitation.

## Use on an iPhone

1. Open the MealMap website in Safari.
2. Open the Share menu and select **Add to Home Screen**.
3. If **Open as Web App** appears, leave it enabled, then tap **Add**.
4. Open MealMap using its Home Screen icon.
5. Allow camera and location access when prompted.

## Implementation

### React components and state

React and ReactDOM provide the interface, and Vite handles development and production builds. `App` holds the records and current view in state. It passes a record and callbacks to `Editor`. The editor collects the form values and calls the save callback.

After the IndexedDB write finishes, `App` updates its records state and closes the editor. `RecordCard` displays each visit, while `RecordMap` displays visits that have saved coordinates.

### Local storage and CRUD

IndexedDB stores the visit fields and photo together in a record identified by its ID. It supports structured records and asynchronous transactions, making it suitable for the app's local storage.

| Operation | Implementation |
| --- | --- |
| Create | A new visit receives a new ID and is saved using `put(record)`. |
| Read | `getAll()` retrieves the stored records. |
| Update | Saving with the existing ID uses `put(record)` to replace that record. |
| Delete | `delete(id)` removes the selected record after confirmation. |

### Camera and location

The Camera API uses `navigator.mediaDevices.getUserMedia()` to open a video preview. Taking a photo captures the frame as a JPEG. Closing the camera stops the video stream. If the camera is unavailable, the app displays a message and users can choose an existing photo.

The Geolocation API uses `navigator.geolocation.getCurrentPosition()` to request one position with a 10-second timeout. The coordinates enter the form and are stored when the user saves the visit. OpenStreetMap displays the saved location. A failed location request displays an error message.

## Project structure

| File | Responsibility |
| --- | --- |
| `src/App.jsx` | Record list, cards, map view and application state. |
| `src/Editor.jsx` | Form input, validation, photo selection and location requests. |
| `src/Camera.jsx` | Camera preview, capture and image resizing. |
| `src/storage.js` | IndexedDB connection, transactions and CRUD functions. |
| `src/sw.js` | Production app caching and offline request handling. |
| `src/main.jsx` | React entry point and production service worker registration. |
| `src/styles.css` | Interface styling and responsive layout. |
| `public/manifest.webmanifest` | PWA name, icons and launch settings. |
| `vite.config.js` | Build configuration and service worker generation. |

## Verification and limitations

Checks recorded on 29 November 2026:

| Check | Result |
| --- | --- |
| Online create, read, update and delete | Passed in isolated desktop Chromium. |
| Reloading saved records and photos | Passed. |
| Closing and reopening the page | Records and photos remained available in the same browser session. |
| Camera capture and geolocation flows | Passed with simulated device inputs. |
| Reopening the hosted application offline | Failed with `net::ERR_FAILED`. |

Physical iPhone camera capture, geolocation, Home Screen launch and closing and reopening the installed app still need confirmation.

The hosted application's offline startup remains a known issue. The map requires an internet connection. Records are local to the browser or installed web app and are not automatically synchronized between devices. Clearing site data can remove saved records and photos.

## References

- [React documentation](https://react.dev/learn)
- [Vite documentation](https://vite.dev/guide/)
- [IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
- [Camera API](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)
- [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation/getCurrentPosition)

Map data: [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
