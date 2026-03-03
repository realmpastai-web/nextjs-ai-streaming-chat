# Next.js AI Streaming Chat

A production-ready real-time AI chat interface built with Next.js 15, Vercel AI SDK, and Server-Sent Events.

![Demo](https://img.shields.io/badge/Live-Demo-blue)
![Next.js](https://img.shields.io/badge/Next.js-15-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)

## Features

- ⚡ Real-time AI response streaming
- 🎨 Clean, responsive chat UI with Tailwind CSS
- 🔒 Type-safe API routes using Next.js App Router
- 🛠️ Error handling and loading states
- 🔄 Support for multiple AI providers (OpenAI, Anthropic, Groq)
- 📱 Mobile-friendly design

## Tech Stack

- **Framework**: Next.js 15 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **AI**: Vercel AI SDK + OpenAI
- **Streaming**: Server-Sent Events (SSE)

## Quick Start

```bash
# Clone the repo
git clone https://github.com/realmpastai-web/nextjs-ai-streaming-chat.git
cd nextjs-ai-streaming-chat

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your OpenAI API key

# Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the result.

## Environment Variables

```env
OPENAI_API_KEY=sk-your-openai-key-here
# Optional: ANTHROPIC_API_KEY=your-anthropic-key
# Optional: GROQ_API_KEY=your-groq-key
```

## Project Structure

```
├── src/
│   ├── app/
│   │   ├── api/chat/route.ts    # AI streaming API endpoint
│   │   ├── layout.tsx           # Root layout
│   │   └── page.tsx             # Chat page
│   └── components/
│       └── Chat.tsx             # Main chat component
├── .env.example
├── next.config.js
├── package.json
└── README.md
```

## How It Works

1. **Client** sends a message → POST to `/api/chat`
2. **Server** streams response → OpenAI sends tokens as generated
3. **SSE** delivers tokens → Each chunk sent via Server-Sent Events
4. **Client** reassembles → `useChat` hook combines tokens into text

## Learn More

Read the full tutorial: [Building Real-Time AI Streaming Apps with Next.js 15](https://dev.to/quantbitrealm/building-realtime-ai-streaming-nextjs)

## Deployment

Deploy with Vercel:

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/realmpastai-web/nextjs-ai-streaming-chat)

## License

MIT © QuantBitRealm

---

Built with ❤️ by [QuantBitRealm](https://github.com/realmpastai-web)
