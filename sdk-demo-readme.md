
# Embeddable WebRTC Interview SDK
Interactive Architecture Demo

This repository contains an interactive technical dashboard that explains how a full Next.js interview platform can be converted into a framework-agnostic embeddable SDK.

The demo is a single HTML file that shows the complete architecture, SDK API design, WebRTC session lifecycle, and integration strategy for embedding the interview experience inside any customer application.

The goal is simple: show how a complex product can be delivered as a drop-in SDK for React, Vue, Angular, or vanilla JS apps.

---

# Live Demo

Deploy the dashboard in under one minute.

Option 1 (Fastest)

1. Go to https://netlify.com/drop
2. Drag the file `sdk-demo-dashboard.html`
3. Netlify instantly gives you a public URL

Option 2

Upload the file to any static hosting provider.

The result is a fully interactive architecture walkthrough that clients can explore directly.

---

# What This Demo Shows

The dashboard contains 8 interactive architecture sections.

01 Architecture

A layered system diagram showing how the SDK runs inside a host application.

Layers included:

Host Application  
SDK Loader  
Shadow DOM Isolation Layer  
Core SDK Runtime  
WebRTC Session Manager

Each layer can be expanded to show implementation details and runtime behavior.

---

02 Public SDK API

The SDK exposes a minimal interface designed for easy integration.

Example usage:

```javascript
InterviewSDK.init({
  apiKey: "CLIENT_API_KEY",
  locale: "en"
})

InterviewSDK.mount("#container", {
  jobId: "job_123",
  candidate: {
    name: "Alex Johnson",
    email: "alex@example.com"
  },
  onComplete: result => {
    console.log(result)
  }
})
```

The dashboard also simulates the full SDK lifecycle with a live event log.

---

03 Bundling Strategy

The SDK supports three bundle formats:

ESM  
CJS  
UMD  

Built using Vite library mode with TypeScript declarations and tree-shaking support.

---

04 WebRTC Session Flow

The interview experience is powered by WebRTC with the following flow:

1 Device permission request  
2 Hardware health check  
3 VAPI voice session initialization  
4 Daily.co video room creation  
5 Event bridge to SDK callbacks  
6 Graceful teardown

---

05 White Label Theming

The SDK supports full runtime customization using CSS variables.

Clients can configure:

Primary color  
Font family  
Logo  
Background style  
Border radius

---

06 Framework Integrations

Examples included in the dashboard:

Vanilla JavaScript  
React  
Vue 3  
Angular

---

07 Versioning Strategy

The SDK uses semantic versioning and automated releases with GitHub Actions.

---

08 Repository Architecture

Example monorepo structure used for SDK development.

packages/
  sdk-core/
  sdk-react/
  examples/

---

# Files In This Repository

sdk-demo-dashboard.html  
README.md

The HTML file contains the entire interactive dashboard.

No build step required.

Just deploy and share.
