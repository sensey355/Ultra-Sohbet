#Ultra Sohbet

npm init -y
npm install express socket.io mongoose cors dotenv
my-chat-app/
├── server.js
├── .env
├── public/
│   ├── index.html
│   ├── style.css
│   └── script.js
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const app = express();
const server = http.createServer(app);
const io = new Server(server, {
  cors: { origin: "*" }
});

app.use(cors());
app.use(express.static('public'));
app.use(express.json());

mongoose.connect(process.env.MONGO_URI || 'mongodb://127.0.0.1:27017/chatapp')
  .then(() => console.log('MongoDB connected'))
  .catch(err => console.log(err));


const UserSchema = new mongoose.Schema({
  username: String,
  avatar: String,
  bio: String,
  role: { type: String, default: 'user' }, // user, mod, admin
  blocked: [String]
});

const MessageSchema = new mongoose.Schema({
  room: String,
  username: String,
  text: String,
  time: Date,
  type: { type: String, default: 'message' } // message, dm
});

const User = mongoose.model('User', UserSchema);
const Message = mongoose.model('Message', MessageSchema);

// Socket.io
io.on('connection', (socket) => {
  console.log('Kullanıcı bağlandı:', socket.id);

  socket.on('join', async (data) => {
    socket.username = data.username;
    socket.join('general');
    // ... (diğer logicler buraya gelecek)
  });

  // Mesaj gönderme vs. buraya yazacağız
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`Server \( {PORT} portunda çalışıyor → http://localhost: \){PORT}`);
});
MONGO_URI=mongodb://127.0.0.1:27017/chatapp
PORT=3000
.
public/index.html
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>ChatUygulamam</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div id="login-screen">
    <h1>💬 ChatUygulamam</h1>
    <input type="text" id="username" placeholder="Kullanıcı adın" maxlength="20">
    <button onclick="login()">Giriş Yap</button>
  </div>

  <div id="chat-screen" class="hidden">
    <div class="container">
      <!-- Sol: Sohbet Alanı -->
      <div class="chat-area" id="chat-area">
        <div class="header">
          <h2 id="room-name">Genel Sohbet</h2>
        </div>
        <div class="messages" id="messages"></div>
        <div class="input-area">
          <input type="text" id="message-input" placeholder="Mesaj yaz...">
          <button onclick="sendMessage()">Gönder</button>
        </div>
      </div>

      <!-- Sağ: Kullanıcı Listesi -->
      <div class="users-sidebar" id="users-sidebar">
        <h3>Çevrimiçi Kullanıcılar</h3>
        <div id="user-list"></div>
      </div>
    </div>
  </div>

  <!-- Profil Modal -->
  <div id="profile-modal" class="modal hidden">
    <div class="modal-content">
      <h2>Profil</h2>
      <input type="file" id="avatar-upload" accept="image/*">
      <img id="profile-avatar" src="" alt="Avatar">
      <textarea id="bio-input" placeholder="Biyografini yaz..."></textarea>
      <button onclick="saveProfile()">Kaydet</button>
      <button onclick="closeModal()">Kapat</button>
    </div>
  </div>

  <script src="/socket.io/socket.io.js"></script>
  <script src="script.js"></script>
</body>
</html>
public/style.css
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: Arial, sans-serif; background: #1e1e1e; color: white; }

.container {
  display: flex;
  height: 100vh;
}

.chat-area {
  flex: 3;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #333;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 15px;
  background: #252525;
}

.message {
  margin: 8px 0;
  padding: 10px;
  border-radius: 8px;
  max-width: 70%;
}

.message.own {
  background: #0d8aff;
  align-self: flex-end;
  margin-left: auto;
}

.users-sidebar {
  flex: 1;
  padding: 15px;
  background: #1e1e1e;
  overflow-y: auto;
}

.user-item {
  padding: 10px;
  cursor: pointer;
  border-radius: 6px;
}

.user-item:hover {
  background: #333;
}

.input-area {
  display: flex;
  padding: 10px;
  background: #1e1e1e;
}

.input-area input {
  flex: 1;
  padding: 12px;
  border: none;
  border-radius: 6px;
  margin-right: 8px;
}

.hidden { display: none !important; }

/* Modal */
.modal {
  position: fixed;
  top: 0; left: 0;
  width: 100%; height: 100%;
  background: rgba(0,0,0,0.8);
  display: flex;
  align-items: center;
  justify-content: center;
}

.modal-content {
  background: #252525;
  padding: 20px;
  border-radius: 10px;
  width: 400px;
}
public/script.js
const socket = io();
let currentUser = '';
let currentRoom = 'general';

function login() {
  const username = document.getElementById('username').value.trim();
  if (!username) return alert("Kullanıcı adı gir!");

  currentUser = username;
  document.getElementById('login-screen').classList.add('hidden');
  document.getElementById('chat-screen').classList.remove('hidden');

  socket.emit('join', { username })

  addMessage('Sistem', `Hoş geldin ${username}!`, 'system');
}

function addMessage(sender, text, type = 'message') {
  const messages = document.getElementById('messages');
  const div = document.createElement('div');
  div.className = `message ${type === 'own' ? 'own' : ''}`;
  div.innerHTML = `<strong>${sender}:</strong> ${text}`;
  messages.appendChild(div);
  messages.scrollTop = messages.scrollHeight;
}

function sendMessage() {
  const input = document.getElementById('message-input');
  const text = input.value.trim();
  if (!text) return;

  socket.emit('chat message', { room: currentRoom, text });
  addMessage(currentUser, text, 'own');
  input.value = '';
}

// Socket dinleyicileri
socket.on('chat message', (data) => {
  if (data.username !== currentUser) {
    addMessage(data.username, data.text);
  }
});

socket.on('user list', (users) => {
  const list = document.getElementById('user-list');
  list.innerHTML = '';
  users.forEach(user => {
    const div = document.createElement('div');
    div.className = 'user-item';
    div.textContent = user;
    div.onclick = () => showUserOptions(user);
    list.appendChild(div);
  });
});

function showUserOptions(username) {
  if (username === currentUser) return;
  const action = confirm(`${username} için ne yapmak istiyorsun?\n\n1: Profil\n2: DM (Gizli)\n3: Engelle`);
):
const express = require('express');
const http = require('http');
const { Server } = require('socket.io');
const mongoose = require('mongoose');
const cors = require('cors');
require('dotenv').config();

const app = express();
const server = http.createServer(app);
const io = new Server(server, { cors: { origin: "*" } });

app.use(cors());
app.use(express.static('public'));
app.use(express.json());

mongoose.connect(process.env.MONGO_URI || 'mongodb://127.0.0.1:27017/chatapp')
  .then(() => console.log('MongoDB connected'))
  .catch(err => console.log(err));

const User = mongoose.model('User', new mongoose.Schema({
  username: String,
  avatar: { type: String, default: '' },
  bio: { type: String, default: '' },
  role: { type: String, default: 'user' },
  blocked: { type: [String], default: [] }
}));

let onlineUsers = new Map(); // socket.id -> username

io.on('connection', (socket) => {
  console.log('Bağlantı:', socket.id);

  socket.on('join', (data) => {
    const { username } = data;
    onlineUsers.set(socket.id, username);
    socket.username = username;
    socket.join('general');

    io.emit('user list', Array.from(onlineUsers.values()));
    socket.broadcast.emit('chat message', { username: 'Sistem', text: `${username} katıldı.` });
  });

  socket.on('chat message', (data) => {
    io.to('general').emit('chat message', {
      username: socket.username,
      text: data.text
    });
  });

  socket.on('private message', ({ to, text }) => {
    const targetSocket = Array.from(onlineUsers.entries())
      .find(([id, name]) => name === to);

    if (targetSocket) {
      const [targetId] = targetSocket;
      io.to(targetId).emit('private message', {
        from: socket.username,
        text
      });
    }
  });

  socket.on('disconnect', () => {
    const username = onlineUsers.get(socket.id);
    onlineUsers.delete(socket.id);
    io.emit('user list', Array.from(onlineUsers.values()));
    if (username) {
      io.emit('chat message', { username: 'Sistem', text: `${username} ayrıldı.` });
    }
  });
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => console.log(`Server http://localhost:${PORT} adresinde çalışıyor`));
2. public/script.js dosyasını güncelle (tamamı):
const socket = io();
let currentUser = '';
let currentRoom = 'general';
let selectedUser = null;

function login() {
  const username = document.getElementById('username').value.trim();
  if (!username) return alert("Kullanıcı adı gir!");

  currentUser = username;
  document.getElementById('login-screen').classList.add('hidden');
  document.getElementById('chat-screen').classList.remove('hidden');

  socket.emit('join', { username });
  addMessage('Sistem', `Hoş geldin ${username}!`, 'system');
}

function addMessage(sender, text, type = 'message') {
  const messages = document.getElementById('messages');
  const div = document.createElement('div');
  div.className = `message ${type}`;
  div.innerHTML = `<strong>${sender}:</strong> ${text}`;
  messages.appendChild(div);
  messages.scrollTop = messages.scrollHeight;
}

function sendMessage() {
  const input = document.getElementById('message-input');
  const text = input.value.trim();
  if (!text) return;

  if (selectedUser) {
    socket.emit('private message', { to: selectedUser, text });
    addMessage(`Sana → ${selectedUser}`, text, 'own');
  } else {
    // Genel mesaj
    socket.emit('chat message', { text });
    addMessage(currentUser, text, 'own');
  }
  input.value = '';
}

socket.on('user list', (users) => {
  const list = document.getElementById('user-list');
  list.innerHTML = '';
  users.forEach(user => {
    if (user === currentUser) return;
    const div = document.createElement('div');
    div.className = 'user-item';
    div.textContent = user;
    div.onclick = () => selectUser(user);
    list.appendChild(div);
  });
});

socket.on('private message', (data) => {
  addMessage(`${data.from} → Sana`, data.text, 'message');
});

function selectUser(username) {
  selectedUser = username;
  document.getElementById('room-name').textContent = `${username} ile Özel Sohbet`;
  document.getElementById('messages').innerHTML = `<p style="text-align:center; color:#aaa;">${username} ile sohbet başlıyor...</p>`;
}

function showUserOptions(username) {
  selectUser(username);
}

document.getElementById('message-input').addEventListener('keypress', (e) => {
  if (e.key === 'Enter') sendMessage();
});
const User = mongoose.model('User', new mongoose.Schema({
  username: { type: String, unique: true },
  avatar: { type: String, default: 'https://via.placeholder.com/150' },
  bio: { type: String, default: 'Merhaba, buradayım!' },
  role: { type: String, default: 'user' },
  blocked: { type: [String], default: [] }
}));

// io.on('connection') içine ekle (mevcut kodların altına):

  socket.on('get profile', async (username) => {
    const user = await User.findOne({ username });
    if (user) {
      socket.emit('profile data', user);
    }
  });

  socket.on('update profile', async (data) => {
    await User.findOneAndUpdate(
      { username: socket.username },
      { avatar: data.avatar, bio: data.bio },
      { upsert: true }
    );
    socket.emit('profile updated', { success: true });
  });:
<div class="header">
  <h2 id="room-name">Genel Sohbet</h2>
  <button onclick="showMyProfile()" style="margin-left: auto;">👤 Profil</button>
</div>
async function showMyProfile() {
  socket.emit('get profile', currentUser);
}

socket.on('profile data', (user) => {
  document.getElementById('profile-avatar').src = user.avatar;
  document.getElementById('bio-input').value = user.bio;
  document.getElementById('profile-modal').classList.remove('hidden');
});

function saveProfile() {
  const avatarInput = document.getElementById('avatar-upload');
  const bio = document.getElementById('bio-input').value;

  let avatarUrl = document.getElementById('profile-avatar').src;

  if (avatarInput.files && avatarInput.files[0]) {
    const reader = new FileReader();
    reader.onload = function(e) {
      avatarUrl = e.target.result;
      updateProfileToServer(avatarUrl, bio);
    };
    reader.readAsDataURL(avatarInput.files[0]);
  } else {
    updateProfileToServer(avatarUrl, bio);
  }
}

function updateProfileToServer(avatar, bio) {
  socket.emit('update profile', { avatar, bio });
  alert("Profil güncellendi!");
  closeModal();
}

function closeModal() {
  document.getElementById('profile-modal').classList.add('hidden');
}

document.getElementById('profile-modal').addEventListener('click', (e) => {
  if (e.target.id === 'profile-modal') closeModal();
});
  socket.on('block user', async (targetUsername) => {
    if (targetUsername === socket.username) return;

    await User.findOneAndUpdate(
      { username: socket.username },
      { $addToSet: { blocked: targetUsername } }
    );
    socket.emit('blocked', { target: targetUsername, action: 'blocked' });
  });

  socket.on('unblock user', async (targetUsername) => {
    await User.findOneAndUpdate(
      { username: socket.username },
      { $pull: { blocked: targetUsername } }
    );
    socket.emit('blocked', { target: targetUsername, action: 'unblocked' });
  });

  socket.on('private message', async ({ to, text }) => {
    const sender = await User.findOne({ username: socket.username });
    if (sender && sender.blocked.includes(to)) {
      socket.emit('chat message', { username: 'Sistem', text: 'Bu kullanıcıyı engellediğin için mesaj gönderemezsin.' });
      return;
    }

    const targetSocket = Array.from(onlineUsers.entries())
      .find(([id, name]) => name === to);

    if (targetSocket) {
      const [targetId] = targetSocket;
      io.to(targetId).emit('private message', {
        from: socket.username,
        text
      });
    }
  });

function selectUser(username) {
  selectedUser = username;
  document.getElementById('room-name').textContent = `${username} ile Özel Sohbet`;
  document.getElementById('messages').innerHTML = `<p style="text-align:center; color:#aaa;">${username} ile sohbet başlıyor...</p>`;
}

function showUserOptions(username) {
  const action = prompt(`${username} için ne yapmak istiyorsun?\n\n1: DM ile sohbet et\n2: Engelle\n3: Engeli Kaldır\n\nSayı gir (1-3):`);

  if (action === '1') {
    selectUser(username);
  } else if (action === '2') {
    if (confirm(`${username} kullanıcısını engellemek istediğine emin misin?`)) {
      socket.emit('block user', username);
      alert(`${username} engellendi.`);
    }
  } else if (action === '3') {
    if (confirm(`${username} engelini kaldırmak istediğine emin misin?`)) {
      socket.emit('unblock user', username);
      alert(`${username} engeli kaldırıldı.`);
    }
  }
}

// Engelleme geri bildirimi
socket.on('blocked', (data) => {
  if (data.action === 'blocked') {
    addMessage('Sistem', `${data.target} engellendi.`, 'system');
  } else {
    addMessage('Sistem', `${data.target} engeli kaldırıldı.`, 'system');
  }
});

  socket.on('set role', async ({ targetUsername, newRole }) => {
    const adminUser = await User.findOne({ username: socket.username });
    
    if (adminUser && adminUser.role === 'admin') {
      await User.updateOne(
        { username: targetUsername },
        { role: newRole } // 'user', 'mod', 'admin'
      );
      io.emit('chat message', { 
        username: 'Sistem', 
        text: `${targetUsername} artık ${newRole} oldu.` 
      });
    } else {
      socket.emit('chat message', { username: 'Sistem', text: 'Bu işlemi sadece Yönetici yapabilir!' });
    }
  });

  socket.on('chat message', (data) => {
    // İleride moderatörlere özel yetki eklenebilir
    io.to('general').emit('chat message', {
      username: socket.username,
      text: data.text,
      role: 'user' // daha sonra gerçek rol çekilecek
    });
  });
)
function showUserOptions(username) {
  const action = prompt(`${username} için ne yapmak istiyorsun?\n\n1: DM ile sohbet et\n2: Engelle\n3: Engeli Kaldır\n4: Rol Değiştir (Sadece Yönetici)\n\nSayı gir:`);

  if (action === '1') {
    selectUser(username);
  } else if (action === '2') {
    if (confirm(`${username} engellensin mi?`)) socket.emit('block user', username);
  } else if (action === '3') {
    if (confirm(`${username} engeli kaldırılsın mı?`)) socket.emit('unblock user', username);
  } else if (action === '4') {
    const newRole = prompt('Yeni rol ne olsun?\nuser / mod / admin');
    if (['user', 'mod', 'admin'].includes(newRole)) {
      socket.emit('set role', { targetUsername: username, newRole });
    }
  }
}
)
socket.on('user list', (users) => {
  const list = document.getElementById('user-list');
  list.innerHTML = '';
  users.forEach(user => {
    if (user === currentUser) return;
    const div = document.createElement('div');
    div.className = 'user-item';
    div.textContent = user;
    div.onclick = () => showUserOptions(user);
    list.appendChild(div);
  });
});
<div class="input-area">
  <button onclick="toggleEmojiPicker()" style="margin-right: 8px; font-size: 20px;">😀</button>
  <input type="text" id="message-input" placeholder="Mesaj yaz...">
  <button onclick="sendMessage()">Gönder</button>
</div>

<div id="emoji-picker" class="emoji-picker hidden">
  <div class="emoji-grid"></div>
</div>
.emoji-picker {
  position: absolute;
  bottom: 70px;
  left: 20px;
  background: #333;
  border: 1px solid #555;
  border-radius: 10px;
  padding: 10px;
  width: 320px;
  max-height: 300px;
  overflow-y: auto;
  box-shadow: 0 4px 15px rgba(0,0,0,0.5);
}

.emoji-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 8px;
  font-size: 24px;
}

.emoji-grid span {
  cursor: pointer;
  padding: 6px;
  border-radius: 6px;
}

.emoji-grid span:hover {
  background: #444;
}
const commonEmojis = ['😀','😂','😍','🥰','😎','😢','😡','👍','👎','❤️','🔥','🎉','👏','🙌','🚀','💡','🙏','😱','🥳','😴'];

function toggleEmojiPicker() {
  const picker = document.getElementById('emoji-picker');
  picker.classList.toggle('hidden');

  if (!picker.querySelector('.emoji-grid').hasChildNodes()) {
    const grid = picker.querySelector('.emoji-grid');
    commonEmojis.forEach(emoji => {
      const span = document.createElement('span');
      span.textContent = emoji;
      span.onclick = () => {
        const input = document.getElementById('message-input');
        input.value += emoji;
        input.focus();
      };
      grid.appendChild(span);
    });
  }
}

document.addEventListener('click', (e) => {
  const picker = document.getElementById('emoji-picker');
  if (!e.target.closest('.emoji-picker') && e.target.textContent !== '😀') {
    picker.classList.add('hidden');
  }
});

const Message = mongoose.model('Message', new mongoose.Schema({
  messageId: String,
  room: String,
  username: String,
  text: String,
  time: { type: Date, default: Date.now },
  edited: { type: Boolean, default: false }
}));ü
  socket.on('chat message', async (data) => {
    const messageId = 'msg_' + Date.now();
    const msg = new Message({
      messageId,
      room: 'general',
      username: socket.username,
      text: data.text
    });
    await msg.save();

    io.to('general').emit('chat message', {
      messageId,
      username: socket.username,
      text: data.text,
      canEdit: true
    });
  });

  socket.on('delete message', async (messageId) => {
    const msg = await Message.findOne({ messageId });
    if (msg && msg.username === socket.username) {
      await Message.deleteOne({ messageId });
      io.to('general').emit('message deleted', messageId);
    }
  });

  socket.on('edit message', async ({ messageId, newText }) => {
    const msg = await Message.findOne({ messageId });
    if (msg && msg.username === socket.username) {
      msg.text = newText;
      msg.edited = true;
      await msg.save();
      io.to('general').emit('message edited', { messageId, newText, edited: true });
    }
  });
function addMessage(sender, text, type = 'message', messageId = null, isOwn = false, edited = false) {
  const messages = document.getElementById('messages');
  const div = document.createElement('div');
  div.className = `message ${isOwn ? 'own' : ''}`;
  div.dataset.messageId = messageId;

  let html = `<strong>\( {sender}:</strong> <span class="msg-text"> \){text}</span>`;
  if (edited) html += ' <small>(düzenlendi)</small>';

  if (isOwn) {
    html += `
      <br>
      <small style="cursor:pointer; color:#ccc;" onclick="editMessage('${messageId}')">Düzenle</small> |
      <small style="cursor:pointer; color:#ff6666;" onclick="deleteMessage('${messageId}')">Sil</small>
    `;
  }

  div.innerHTML = html;
  messages.appendChild(div);
  messages.scrollTop = messages.scrollHeight;
}
function deleteMessage(messageId) {
  if (confirm('Bu mesajı silmek istediğine emin misin?')) {
    socket.emit('delete message', messageId);
  }
}

function editMessage(messageId) {
  const newText = prompt('Mesajı düzenle:', '');
  if (newText !== null && newText.trim() !== '') {
    socket.emit('edit message', { messageId, newText: newText.trim() });
  }
}

socket.on('message deleted', (messageId) => {
  const msg = document.querySelector(`[data-message-id="${messageId}"]`);
  if (msg) msg.remove();
});

socket.on('message edited', ({ messageId, newText, edited }) => {
  const msg = document.querySelector(`[data-message-id="${messageId}"] .msg-text`);
  if (msg) {
    msg.textContent = newText;
    if (edited) {
      // (düzenlendi) yazısını ekle
    }
  }
});
<div class="container">
  <!-- Sol: Sohbet Alanı -->
  <div class="chat-area" id="chat-area">
    <div class="header">
      <h2 id="room-name">Genel Sohbet</h2>
      <button onclick="showMyProfile()" style="margin-left: auto;">👤 Profil</button>
    </div>
    <div class="messages" id="messages"></div>
    <div class="input-area">
      <button onclick="toggleEmojiPicker()" style="margin-right: 8px; font-size: 20px;">😀</button>
      <input type="text" id="message-input" placeholder="Mesaj yaz...">
      <button onclick="sendMessage()">Gönder</button>
    </div>
  </div>

  <!-- Ayırıcı -->
  <div class="resizer" id="resizer"></div>

  <!-- Sağ: Kullanıcı Listesi -->
  <div class="users-sidebar" id="users-sidebar">
    <h3>Çevrimiçi Kullanıcılar</h3>
    <div id="user-list"></div>
  </div>
</div>
.container {
  display: flex;
  height: 100vh;
  position: relative;
}

.chat-area {
  flex: 3;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #333;
  min-width: 300px;
}

.users-sidebar {
  flex: 1;
  padding: 15px;
  background: #1e1e1e;
  overflow-y: auto;
  min-width: 180px;
}

.resizer {
  width: 5px;
  background: #444;
  cursor: col-resize;
  position: relative;
}

.resizer:hover {
  background: #0d8aff;
}

/* Emoji picker konumu */
.emoji-picker {
  position: absolute;
  bottom: 70px;
  left: 20px;
  z-index: 100;
}
const resizer = document.getElementById('resizer');
const chatArea = document.getElementById('chat-area');
const usersSidebar = document.getElementById('users-sidebar');

let isResizing = false;

resizer.addEventListener('mousedown', (e) => {
  isResizing = true;
  document.body.style.cursor = 'col-resize';
});

document.addEventListener('mousemove', (e) => {
  if (!isResizing) return;

  const containerWidth = document.querySelector('.container').offsetWidth;
  const newChatWidth = e.clientX;

  if (newChatWidth > 250 && newChatWidth < containerWidth - 180) {
    chatArea.style.flex = `0 0 ${newChatWidth}px`;
  }
});

document.addEventListener('mouseup', () => {
  isResizing = false;
  document.body.style.cursor = 'default';
});
<div class="container">
  <!-- Sol: Sohbet Alanı -->
  <div class="chat-area" id="chat-area">
    <div class="header">
      <h2 id="room-name">Genel Sohbet</h2>
      <button onclick="showMyProfile()" style="margin-left: auto;">👤 Profil</button>
    </div>
    <div class="messages" id="messages"></div>
    <div class="input-area">
      <button onclick="toggleEmojiPicker()" style="margin-right: 8px; font-size: 20px;">😀</button>
      <input type="text" id="message-input" placeholder="Mesaj yaz...">
      <button onclick="sendMessage()">Gönder</button>
    </div>
  </div>

  <!-- Ayırıcı -->
  <div class="resizer" id="resizer"></div>

  <!-- Sağ: Kullanıcı Listesi -->
  <div class="users-sidebar" id="users-sidebar">
    <h3>Çevrimiçi Kullanıcılar</h3>
    <div id="user-list"></div>
  </div>
</div>
2. public/style.css dosyasını güncelle
Aşağıdaki stilleri ekle / güncelle:
.container {
  display: flex;
  height: 100vh;
  position: relative;
}

.chat-area {
  flex: 3;
  display: flex;
  flex-direction: column;
  border-right: 1px solid #333;
  min-width: 300px;
}

.users-sidebar {
  flex: 1;
  padding: 15px;
  background: #1e1e1e;
  overflow-y: auto;
  min-width: 180px;
}

.resizer {
  width: 5px;
  background: #444;
  cursor: col-resize;
  position: relative;
}

.resizer:hover {
  background: #0d8aff;
}

/* Emoji picker konumu */
.emoji-picker {
  position: absolute;
  bottom: 70px;
  left: 20px;
  z-index: 100;
}
const resizer = document.getElementById('resizer');
const chatArea = document.getElementById('chat-area');
const usersSidebar = document.getElementById('users-sidebar');

let isResizing = false;

resizer.addEventListener('mousedown', (e) => {
  isResizing = true;
  document.body.style.cursor = 'col-resize';
});

document.addEventListener('mousemove', (e) => {
  if (!isResizing) return;

  const containerWidth = document.querySelector('.container').offsetWidth;
  const newChatWidth = e.clientX;

  if (newChatWidth > 250 && newChatWidth < containerWidth - 180) {
    chatArea.style.flex = `0 0 ${newChatWidth}px`;
  }
});

document.addEventListener('mouseup', () => {
  isResizing = false;
  document.body.style.cursor = 'default';
});
socket.on('join', async (data) => {
    const { username } = data;
    onlineUsers.set(socket.id, username);
    socket.username = username;
    socket.join('general');

    const oldMessages = await Message.find({ room: 'general' })
      .sort({ time: 1 })
      .limit(100); // son 100 mesaj

    socket.emit('load old messages', oldMessages);

    io.emit('user list', Array.from(onlineUsers.values()));
    socket.broadcast.emit('chat message', { username: 'Sistem', text: `${username} katıldı.` });
  });
socket.on('chat message', async (data) => {
    const messageId = 'msg_' + Date.now();
    const msg = new Message({
      messageId,
      room: 'general',
      username: socket.username,
      text: data.text
    });
    await msg.save();

    io.to('general').emit('chat message', {
      messageId,
      username: socket.username,
      text: data.text,
      canEdit: true
    });
  });
socket.on('load old messages', (messages) => {
  const messagesDiv = document.getElementById('messages');
  messagesDiv.innerHTML = ''; // temizle

  messages.forEach(msg => {
    const isOwn = msg.username === currentUser;
    addMessage(
      msg.username, 
      msg.text, 
      'message', 
      msg.messageId, 
      isOwn, 
      msg.edited || false
    );
  });
});
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Segoe UI', sans-serif; background: #0f0f0f; color: #eee; }

.container { display: flex; height: 100vh; }

.chat-area {
  flex: 3;
  display: flex;
  flex-direction: column;
  background: #1a1a1a;
  min-width: 300px;
}

.header {
  padding: 15px;
  background: #111;
  display: flex;
  align-items: center;
  border-bottom: 1px solid #333;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.message {
  max-width: 65%;
  padding: 12px 16px;
  border-radius: 18px;
  position: relative;
}

.message.own {
  background: #0d8aff;
  color: white;
  align-self: flex-end;
  border-bottom-right-radius: 4px;
}

.message:not(.own) {
  background: #2a2a2a;
  align-self: flex-start;
  border-bottom-left-radius: 4px;
}

.user-item {
  padding: 12px 10px;
  cursor: pointer;
  border-radius: 8px;
}

.user-item:hover {
  background: #333;
}

.input-area {
  padding: 12px;
  background: #111;
  display: flex;
  align-items: center;
  gap: 8px;
}

.resizer {
  width: 6px;
  background: #222;
  cursor: col-resize;
}

.resizer:hover { background: #0d8aff; }

.emoji-picker {
  position: absolute;
  bottom: 80px;
  left: 60px;
  background: #222;
  border: 1px solid #444;
  border-radius: 12px;
  padding: 12px;
  width: 340px;
  max-height: 280px;
  overflow-y: auto;
  box-shadow: 0 5px 20px rgba(0,0,0,0.6);
  z-index: 1000;
}

.emoji-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 10px;
  font-size: 26px;
}

.emoji-grid span:hover {
  transform: scale(1.3);
  background: #333;
  border-radius: 8px;
}
function logout() {
  if (confirm("Çıkış yapmak istediğine emin misin?")) {
    window.location.reload();
  }
}
server.js
.env
.
