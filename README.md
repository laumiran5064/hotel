const express = require('express');
const multer = require('multer');
const path = require('path');
const cors = require('cors');
const app = express();

app.use(cors());
app.use(express.json());
app.use('/uploads', express.static(path.join(__dirname, 'public/uploads')));

const storage = multer.diskStorage({
  destination: (req, file, cb) => cb(null, 'public/uploads'),
  filename: (req, file, cb) => {
    const ext = path.extname(file.originalname);
    const filename = `${Date.now()}-${Math.random().toString(36).substr(2, 6)}${ext}`;
    cb(null, filename);
  }
});
const upload = multer({ storage });

let rooms = [
  { id: 1, name: 'Deluxe King', description: 'Spacious room with king bed', image: '/uploads/king.jpg', available: 10 },
  { id: 2, name: 'Twin Deluxe', description: 'Two single beds, modern decor', image: '/uploads/twin.jpg', available: 5 }
];

app.post('/api/upload', upload.single('file'), (req, res) => {
  if (!req.file) return res.status(400).json({ error: 'No file uploaded' });
  res.json({ url: `/uploads/${req.file.filename}` });
});

app.patch('/api/rooms/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const index = rooms.findIndex(r => r.id === id);
  if (index === -1) return res.status(404).json({ error: 'Room not found' });
  rooms[index] = { ...rooms[index], ...req.body };
  res.json(rooms[index]);
});

app.put('/api/rooms/:id', (req, res) => {
  const id = parseInt(req.params.id);
  const index = rooms.findIndex(r => r.id === id);
  if (index === -1) return res.status(404).json({ error: 'Room not found' });
  rooms[index].available += req
