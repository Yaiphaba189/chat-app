# Encrypted Chat

A real-time chat app that encrypts text messages in the browser before sending them. The server stores and relays the encrypted text without the keys needed to read it.

Built with Next.js, Socket.IO, PostgreSQL and the browser's Web Crypto API.

## Features

- Encrypted one-to-one text messages
- Real-time delivery and online status
- Image and document sharing (files are not encrypted, see [Security](#security))
- Email and password accounts, with passwords hashed using bcrypt

## How the encryption works

1. The browser creates a 2048-bit RSA-OAEP key pair. The public key goes to the server, and the private key stays in the browser.
2. Each message is encrypted with AES-256-GCM.
3. The AES key is encrypted twice, once for the recipient and once for the sender, so both can read the conversation.
4. The server saves the encrypted message and passes it on over Socket.IO.

The cryptography is in [`frontend/lib/crypto.ts`](frontend/lib/crypto.ts).

## Run it

You need Node.js 20.9 or later and PostgreSQL.

**1. Start the backend**

```bash
git clone https://github.com/Yaiphaba189/chat-app
cd chat-app/backend
npm install
```

Create `backend/.env` with your database address:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/chat_db?schema=public"
```

```bash
npx prisma generate
npx prisma db push
npm run dev
```

**2. Start the frontend**

In a second terminal, from the `chat-app` folder:

```bash
cd frontend
npm install
```

Create `frontend/.env.local`. You can generate a secret with `openssl rand -base64 32`:

```env
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-generated-secret"
NEXT_PUBLIC_BACKEND_URL="http://localhost:4000"
```

```bash
npm run dev
```

**3. Try it**

Open http://localhost:3000 and register an account. Register a second account in a private window, then start a chat between them.

## Project structure

| Path | Contents |
| --- | --- |
| [`frontend/app/`](frontend/app) | Pages and API routes |
| [`frontend/components/Chat/`](frontend/components/Chat) | Chat interface, encryption and decryption |
| [`backend/server.ts`](backend/server.ts) | Socket.IO server |
| [`backend/routes.ts`](backend/routes.ts) | REST API |
| [`backend/prisma/schema.prisma`](backend/prisma/schema.prisma) | Database schema |

## Security

This is a learning project and has not had a security review. Do not use it for sensitive conversations. Known gaps:

- **Uploaded files are not encrypted.** Anyone with a file's link can open it.
- **The backend does not verify callers.** It trusts the user details sent with a request, including requests to change a public key. Fixing this comes before any public deployment.
- **Private keys are kept in `localStorage`.** A cross-site scripting bug could expose them. They also exist in one browser only, so messages cannot be read on another device.

## Troubleshooting

- **`JWEDecryptionFailed`:** check `NEXTAUTH_SECRET`, restart the frontend and clear your cookies.
- **Cannot connect to the backend:** check that it is running on port 4000.

## License

MIT
