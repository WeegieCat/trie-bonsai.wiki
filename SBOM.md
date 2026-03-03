# 📦 Software Bill of Materials (Simplified SBOM)

## 1. Frontend (Next.js / Client-side)
| Component | Function |
| :--- | :--- |
| **Next.js** | React Framework / App Routing |
| **Three.js** | Core 3D Rendering Engine |
| **@react-three/fiber** | React Bridge for Three.js |
| **@react-three/drei** | Three.js Helpers & Controls (OrbitControls, etc.) |
| **d3-force-3d** | 3D Force-Directed Graph Physics |
| **troika-three-text** | High-performance 3D Text Rendering |
| **Zustand** | State Management (Tree & UI State) |

## 2. Backend (Cloudflare Workers / API)
| Component | Function |
| :--- | :--- |
| **Hono** | Lightweight Web Framework for Edge |
| **Drizzle ORM** | Type-safe SQL ORM for D1 |
| **Zod** | Schema Validation (API Request/Response) |
| **Lucide React** | UI Icon Set |

## 3. Infrastructure (Managed Services)
| Component | Role |
| :--- | :--- |
| **Cloudflare Workers** | Edge Runtime (Serverless API) |
| **Cloudflare D1** | SQL Database (Bonsai Metadata) |
| **Cloudflare R2** | Object Storage (Bonsai Snapshots) |
| **Vercel / Pages** | Frontend Hosting |

## 4. Development Tools
| Component | Role |
| :--- | :--- |
| **TypeScript** | Static Type Checking |
| **Wrangler** | Cloudflare CLI for Deployment |
| **Drizzle Kit** | DB Migration & Schema Management |