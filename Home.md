# Welcome to the Talos: Photo Assistant wiki!

## Technical Privacy & Architecture Statement
Talos is engineered with a privacy-first, local-first philosophy. Our architecture ensures that your high-resolution original media remains on your local machine while leveraging enterprise-grade AI for visual reasoning.

**1. Zero-Knowledge Authentication**
Talos does not implement a proprietary account system.

No User Databases: We do not collect names, emails, or personal identifiers.

Apple-Native Auth: Subscription status is verified via Apple’s secure App Store JWT (JSON Web Tokens). Your identity is managed entirely by Apple; Talos: Photo Assistant never sees your credentials.

**2. Transient Inference Pipeline**
To provide high-quality AI photography coaching and metadata generation without requiring a local workstation-grade GPU, Talos utilizes a secure cloud inference bridge.

JPEG Proxying: When an image is scanned or discussed, Talos generates a temporary, downsampled JPEG proxy.

Encrypted Transmission: Proxies are transmitted via TLS 1.3 to our dedicated inference cluster.

Stateless Processing: Images are held in volatile memory (RAM) only for the duration of the inference request.

Immediate Deletion: Once the AI generates the text-based description or response, the proxy is purged from our servers. We do not store images, and we do not use your photos for model training.

**3. Metadata Autonomy (XMP)**
We believe you should own the fruits of your AI-assisted organization.

Standardized Sidecars: All AI-generated descriptions and tags are written to industry-standard XMP (Extensible Metadata Platform) sidecars stored locally on your Mac.

No Vendor Lock-in: Because metadata is stored in sidecars, your tags remain accessible in Adobe Lightroom, Capture One, and other pro-grade tools even if your Talos subscription ends.

**4. Hardware Transparency**
The $19.99/mo subscription directly funds the high-performance compute required for deep visual analysis.

Inference Tier: We utilize dedicated LLM hardware.

Why not local? While modern Mac Neural Engines are powerful, the complex "Photography Instructor" conversations and narrative sequencing require high-VRAM workstation GPUs to provide real-time, nuanced feedback.

We aren't perfect, even with AI. Please file an issue if you find one, and we will fix it as quickly as possible.