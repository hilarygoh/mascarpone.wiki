Welcome to the mascarpone wiki!

# Tried Tesseract.js, OCR recognition was poor. 
* did not detect multiple numbers well
* has to be white background, black text - does not handle background colours/features
* using Jimp for image processing was difficult - kept running into 'fs' module not found

`import Tesseract from 'tesseract.js';`
`async function recognize (image, langs, options) `
`{`
  `const worker = Tesseract.createWorker(options);`
  `await worker.load();`
  `await worker.loadLanguage(langs);`
  `await worker.initialize(langs);`
  `await worker.setParameters({tessedit_char_whitelist: "0123456789"})`
  `return worker.recognize(image)`
    `.finally(async () => {`
      `await worker.terminate();`
    `});`
`}`


# Trying with react-native-vision-camera
https://github.com/mrousavy/react-native-vision-camera