# odd-doctor Website

The official odd-doctor programming language website, built entirely with odd-doctor.

## Features

- Homepage with hero section and features
- Documentation page
- Examples page
- Dark theme with catppuccin colors
- Nerd font icons
- Responsive design

## Development

```bash
# Install odd-doctor
brew install odddoc

# Build the website
oddoc run build.doctorodd

# Start dev server
npm run dev
```

## Deployment to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

## Project Structure

```
odd-doctor-website/
├── build.doctorodd      # odd-doctor build script
├── server.js            # Node.js server
├── package.json         # npm config
├── vercel.json          # Vercel config
└── public/              # Generated files
    ├── index.html
    ├── docs.html
    ├── examples.html
    ├── css/
    │   └── style.css
    └── js/
        └── main.js
```

## License

MIT - oddcorp
