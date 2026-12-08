# Valentín Mora — Personal Portfolio

Personal portfolio of **Valentín Mora**, Telecommunications Engineer (UNRC) with nearly four years of production NOC experience focused on **DevOps, Cloud Infrastructure, Observability, and Automation**.

**Live Site:** [valenchu92.github.io/portfolio](https://valenchu92.github.io/portfolio/)

---

## Featured Projects

1. **NOAA/GOES Climate & Nowcasting System (`PPS_Server`)** — Containerized microservices platform on Ubuntu Linux for real-time satellite image ingestion/cropping and meteorological telemetry, hardened with multi-stage Docker builds, non-root containers, Nginx proxy protections, InfluxDB, Grafana, and Watchtower.
   - [Repository](https://github.com/Valenchu92/PPS_Server)
2. **PowerLogic CM4000 Telemetry & Alerting** — Containerized Modbus-TCP telemetry and alerting platform using Docker Compose, Telegraf, InfluxDB 2.x, Streamlit, and Python.
   - [Repository](https://github.com/danunziata/TP_FINAL-TCP_IP_2025-Grupo_1)
3. **Dynamic Scaling on Kubernetes (HPA)** — Minikube autoscaling evaluation using declarative YAML manifests, NGINX Ingress/Load Balancer, and Horizontal Pod Autoscaler policies.
   - [Report (PDF)](./docs/kubernetes-scalability-report.pdf)
4. **2G & 4G LTE Cellular Network with SDR** — Deployment and protocol analysis of GSM and LTE mobile networks on Linux using Ettus USRP B210, OsmoBTS, and srsRAN.
   - [Report (PDF)](./docs/4g-sdr-network-report.pdf)
5. **Biometric Signature Verification** — Prototype comparing Autoencoders and Siamese Networks against SIFT, ORB, and AKAZE feature matching.
   - [Short Paper (PDF)](./docs/signature-verification-paper.pdf)

---

## Architecture & Repository Structure

Built as a zero-dependency static site with **HTML5, CSS3 (BEM + CSS Custom Properties), and Vanilla JavaScript**:

```text
.
├── index.html   # Single-page markup (Hero, Work, Certifications, About, Contact)
├── index.css    # Responsive styles, local @font-face declarations, and BEM layout
├── index.js     # Keyboard focus accessibility (user-is-tabbing) & back-to-top toggle
├── docs/        # Public technical reports and short paper (PDF)
├── fonts/       # Local HK Grotesk and Jost web fonts
└── images/      # Portrait, UNRC crest SVG, project visuals, and icons
```

---

## Local Preview

No dependencies or build step are required. Serve the repository root with any static HTTP server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

---

## Contact

- **Email:** [valenmora1992@gmail.com](mailto:valenmora1992@gmail.com)
- **LinkedIn:** [linkedin.com/in/valentinmora1992](https://www.linkedin.com/in/valentinmora1992)
- **GitHub:** [github.com/Valenchu92](https://github.com/Valenchu92)

---

## License & Attribution

Licensed under the **GNU General Public License v3.0** ([LICENSE.md](./LICENSE.md)).  
Built on the open-source [portfolio-template](https://github.com/nisarhassan12/portfolio-template) by [Nisar Hassan Naqvi](https://nisar.dev).
