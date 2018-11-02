
Webscraping
Puppeteer - headless chrome
If Chromium complains about not having a linux sandbox, use this dangerous non-sandboxed version:

const browser = await puppeteer.launch({args: ['--no-sandbox', '--disable-setuid-sandbox']});