# SafeNest dashboard

Ward dashboard for SafeNest, a patient-safety system that uses RFID cards and Bluetooth bands. It won 2nd place at Technothon 2025.

**Live:** https://safe-nest-dashboard.vercel.app

- **Patients:** search, add and remove them, open a profile, or change a band's status
- **Hubs:** how full each one is
- **Bands:** pair a Bluetooth band from the browser. If it disconnects, a red alert appears and the page tries to reconnect.

The patients and hubs are samples, and changes last until you reload.

Pairing uses Web Bluetooth, which works in Chrome and Edge on a computer or Android, over HTTPS or on localhost. Safari and Firefox don't support it.

## Run it

There is nothing to install. From this folder:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

`index.html` is the page, `script.js` has the behaviour and `styles.css` the styling. Tailwind CSS, Chart.js and the icons load from a CDN. The React version of this dashboard is in [SafeNest](https://github.com/TanishSen/SafeNest).
