# File Processing
> File uploads, parsing, এবং manipulation

## সূচিপত্র
- [File Uploads](#file-uploads)
- [CSV Processing](#csv-processing)
- [PDF Generation](#pdf-generation)
- [Image Processing](#image-processing)

---

## File Uploads

### Multer

```bash
npm install multer
```

```javascript
import multer from 'multer';

const storage = multer.diskStorage({
  destination: 'uploads/',
  filename: (req, file, cb) => {
    cb(null, `${Date.now()}-${file.originalname}`);
  }
});

const upload = multer({
  storage,
  limits: { fileSize: 5 * 1024 * 1024 }, // 5MB
  fileFilter: (req, file, cb) => {
    if (file.mimetype.startsWith('image/')) {
      cb(null, true);
    } else {
      cb(new Error('Only images allowed'));
    }
  }
});

app.post('/upload', upload.single('file'), (req, res) => {
  res.json({ file: req.file });
});
```

---

## CSV Processing

```bash
npm install csv-parser fast-csv
```

```javascript
import fs from 'fs';
import csv from 'csv-parser';

// Read CSV
const results = [];
fs.createReadStream('data.csv')
  .pipe(csv())
  .on('data', (data) => results.push(data))
  .on('end', () => console.log(results));

// Write CSV
import { format } from '@fast-csv/format';

const stream = format({ headers: true });
stream.pipe(fs.createWriteStream('output.csv'));

stream.write({ name: 'John', age: 30 });
stream.end();
```

---

## PDF Generation

```bash
npm install pdfkit
```

```javascript
import PDFDocument from 'pdfkit';

const doc = new PDFDocument();
doc.pipe(fs.createWriteStream('output.pdf'));

doc.fontSize(25).text('Hello PDF!');
doc.addPage().text('Page 2');

doc.end();
```

---

## Image Processing

```bash
npm install sharp
```

```javascript
import sharp from 'sharp';

// Resize image
await sharp('input.jpg')
  .resize(300, 200)
  .toFile('output.jpg');

// Generate thumbnail
await sharp('image.jpg')
  .resize(150, 150, { fit: 'cover' })
  .toFile('thumb.jpg');
```

---

**পরবর্তী**: [Task Scheduling](./66-task-scheduling.md)
