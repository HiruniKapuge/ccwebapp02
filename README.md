# ccwebapp02

A cloud computing web application built with Node.js and Express.js.

## Features

- 🚀 Fast and lightweight Express.js server
- ☁️ Cloud-ready architecture
- 📱 Responsive design
- 🎨 Modern UI with gradient styling
- 🔧 RESTful API endpoints
- 📄 EJS templating engine

## Prerequisites

- Node.js (v14 or higher)
- npm (Node Package Manager)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/HiruniKapuge/ccwebapp02.git
cd ccwebapp02
```

2. Install dependencies:
```bash
npm install
```

## Usage

### Development Mode

Run the application with auto-reload on file changes:
```bash
npm run dev
```

### Production Mode

Run the application in production:
```bash
npm start
```

The application will be available at `http://localhost:3000`

## Available Routes

- `GET /` - Home page
- `GET /about` - About page
- `GET /api/health` - Health check endpoint (returns JSON)

## Project Structure

```
ccwebapp02/
├── public/           # Static files
│   └── css/
│       └── style.css
├── views/            # EJS templates
│   ├── index.ejs
│   ├── about.ejs
│   └── 404.ejs
├── server.js         # Main application file
├── package.json      # Project dependencies
└── README.md         # Project documentation
```

## Environment Variables

You can customize the port by setting the `PORT` environment variable:
```bash
PORT=8080 npm start
```

## Technologies Used

- **Backend**: Node.js, Express.js
- **Frontend**: HTML5, CSS3, EJS
- **Dev Tools**: Nodemon

## License

ISC