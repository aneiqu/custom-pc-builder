Custom PC Builder
I built this React app to prepare custom PC quotes at work without retyping the parts list each time a customer changes a component. Enter the net price and quantity for each part, then set a markup for the whole build or override it for individual items. The app shows prices in PLN with 23% VAT and lets you hide purchase costs when sharing a quote. Use Pobierz to save a build as JSON and Importuj to load it again.

Example quote for an eight-part PC with a 10% markup
Run locally
With Node.js and npm installed, run these commands from the project directory.
npm install
npm run dev
Open the local URL printed by Vite. Select Dodaj to add a component and set Narzut to 1.10 for a 10% markup.
Built with
React, JavaScript, Vite and Tailwind CSS.

Screenshots

![screenshot_1](./Screenshot_2.png)

![screenshot_2](./Screenshot_1.png)
