# OnPremise SRT Server — Documentation

![GitHub Pages](https://img.shields.io/badge/docs-GitHub%20Pages-blue)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20ES-green)
![License](https://img.shields.io/badge/license-proprietary-orange)

**Official website:** [StreamRus](https://streamrus.com/) · **Documentation / Documentación:** [Choose a language / Elige idioma](https://streamrus.github.io/onpremise-srt-server-docs/)

## English

OnPremise SRT Server by StreamRus is an **on-premises software and operating-system image** installed on compatible physical hardware. It is intended for professional broadcast and IPTV contribution and distribution workflows. Its technical behavior, supported hardware and protocols are defined by the manufacturer; check the documentation for the relevant product version and verify compatibility before deployment.

This repository contains **documentation only**. The proprietary software and its license are distributed separately.

### What is it used for?

The manufacturer documents workflows including:

- Carrying an SRT contribution over a WAN into a headend UDP/RTP multicast distribution workflow. The SRT-to-UDP/RTP MPEG-TS example is a documented workflow, not a claim of universal format conversion.
- Replicating an input to point-to-point or point-to-multipoint outputs.
- Separating networks across multiple physical interfaces and LANs/VLANs, including selecting an interface for UDP multicast.
- Distributing streams to RTMP/RTMPS endpoints.

### Protocols documented by the manufacturer

| Direction | Protocols |
| --- | --- |
| Inputs | RTMP/S pull, RTSP pull, HTTP pull, HLS, DASH, UDP unicast/multicast, SRT Caller/Listener/Rendezvous |
| Outputs | UDP unicast/multicast, SRT Caller/Listener/Rendezvous, RTMP/S |

This is a summary of the vendor documentation, not a compatibility guarantee for every version or deployment. Review the current manuals and verify version and endpoint compatibility before deployment.

### Documentation

- [English documentation](https://streamrus.github.io/onpremise-srt-server-docs/en/index.html) · [Spanish documentation](https://streamrus.github.io/onpremise-srt-server-docs/es/index.html) · [Language selector](https://streamrus.github.io/onpremise-srt-server-docs/)
- **Features:** [EN](https://streamrus.github.io/onpremise-srt-server-docs/en/features.html) · [ES](https://streamrus.github.io/onpremise-srt-server-docs/es/features.html)
- **Installation and hardware:** [Installation EN](https://streamrus.github.io/onpremise-srt-server-docs/en/install.html) · [Instalación ES](https://streamrus.github.io/onpremise-srt-server-docs/es/install.html) · [Hardware EN](https://streamrus.github.io/onpremise-srt-server-docs/en/hardware.html) · [Hardware ES](https://streamrus.github.io/onpremise-srt-server-docs/es/hardware.html)
- **Architecture:** [SRT Gateway architecture EN](https://streamrus.github.io/onpremise-srt-server-docs/en/srt-gateway-architecture.html) · [Arquitectura SRT gateway ES](https://streamrus.github.io/onpremise-srt-server-docs/es/arquitectura-srt-gateway.html)
- **Use cases:** [IPTV headend EN](https://streamrus.github.io/onpremise-srt-server-docs/en/use-cases-iptv-headend.html) · [Casos de uso de cabecera IPTV ES](https://streamrus.github.io/onpremise-srt-server-docs/es/casos-de-uso-cabecera-iptv.html) · [SRT to UDP/RTP headend workflow EN](https://streamrus.github.io/onpremise-srt-server-docs/en/headend-srt-to-udp-rtp.html) · [Flujo SRT a UDP/RTP ES](https://streamrus.github.io/onpremise-srt-server-docs/es/headend-srt-to-udp-rtp.html)
- **FAQ:** [EN](https://streamrus.github.io/onpremise-srt-server-docs/en/faq.html) · [ES](https://streamrus.github.io/onpremise-srt-server-docs/es/faq.html)
- **Full manuals in Markdown:** [English manual index](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/md/index.html) · [Índice de manuales en español](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/md/index.html) · [Installation EN](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/md/installation.html) · [Instalación ES](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/md/installacion.html)
- **REST API:** [Overview EN](https://streamrus.github.io/onpremise-srt-server-docs/en/api.html) · [Resumen ES](https://streamrus.github.io/onpremise-srt-server-docs/es/api.html) · [Full manual EN](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/md/api-rest.html) · [Manual completo ES](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/md/api-rest.html)
- **Original PDF manuals:** [English PDF index](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/pdf/index.html) · [Índice de PDF en español](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/pdf/index.html)
- [Documentation license](LICENSE-DOCS.md)

The published documentation site is hosted on GitHub Pages. This repository keeps the source documentation under `docs/`; use the published links above rather than assuming a Pages publishing source.

## Español

OnPremise SRT Server de StreamRus es una **solución local de software e imagen de sistema operativo** que se instala en hardware físico compatible. Está destinada a flujos profesionales de contribución y distribución broadcast e IPTV. El fabricante define el comportamiento técnico, el hardware y los protocolos admitidos; consulta la documentación de la versión correspondiente y verifica la compatibilidad antes del despliegue.

Este repositorio contiene **solo documentación**. El software propietario y su licencia se distribuyen por separado.

### ¿Para qué se utiliza?

El fabricante documenta, entre otros, estos flujos:

- Recibir contribución SRT a través de una WAN y distribuirla como UDP/RTP multicast en una cabecera. El ejemplo SRT a UDP/RTP con MPEG-TS es un flujo documentado, no una afirmación de conversión universal de formatos.
- Replicar una entrada hacia salidas punto a punto o punto a multipunto.
- Separar redes mediante varias interfaces físicas y LAN/VLAN, incluida la selección de interfaz para UDP multicast.
- Distribuir flujos hacia endpoints RTMP/RTMPS.

### Protocolos documentados por el fabricante

| Dirección | Protocolos |
| --- | --- |
| Entradas | RTMP/S pull, RTSP pull, HTTP pull, HLS, DASH, UDP unicast/multicast, SRT Caller/Listener/Rendezvous |
| Salidas | UDP unicast/multicast, SRT Caller/Listener/Rendezvous, RTMP/S |

Este resumen refleja la documentación del proveedor; no garantiza compatibilidad para todas las versiones o despliegues. Revisa los manuales vigentes y comprueba la compatibilidad de versiones y endpoints antes de instalar.

### Documentación

- [Documentación en español](https://streamrus.github.io/onpremise-srt-server-docs/es/index.html) · [English documentation](https://streamrus.github.io/onpremise-srt-server-docs/en/index.html) · [Selector de idioma / Language selector](https://streamrus.github.io/onpremise-srt-server-docs/)
- **Características:** [ES](https://streamrus.github.io/onpremise-srt-server-docs/es/features.html) · [EN](https://streamrus.github.io/onpremise-srt-server-docs/en/features.html)
- **Instalación y hardware:** [Instalación ES](https://streamrus.github.io/onpremise-srt-server-docs/es/install.html) · [Installation EN](https://streamrus.github.io/onpremise-srt-server-docs/en/install.html) · [Hardware ES](https://streamrus.github.io/onpremise-srt-server-docs/es/hardware.html) · [Hardware EN](https://streamrus.github.io/onpremise-srt-server-docs/en/hardware.html)
- **Arquitectura:** [Arquitectura SRT gateway ES](https://streamrus.github.io/onpremise-srt-server-docs/es/arquitectura-srt-gateway.html) · [SRT Gateway architecture EN](https://streamrus.github.io/onpremise-srt-server-docs/en/srt-gateway-architecture.html)
- **Casos de uso:** [Cabecera IPTV ES](https://streamrus.github.io/onpremise-srt-server-docs/es/casos-de-uso-cabecera-iptv.html) · [IPTV headend EN](https://streamrus.github.io/onpremise-srt-server-docs/en/use-cases-iptv-headend.html) · [Flujo de cabecera SRT a UDP/RTP ES](https://streamrus.github.io/onpremise-srt-server-docs/es/headend-srt-to-udp-rtp.html) · [SRT to UDP/RTP headend workflow EN](https://streamrus.github.io/onpremise-srt-server-docs/en/headend-srt-to-udp-rtp.html)
- **Preguntas frecuentes:** [ES](https://streamrus.github.io/onpremise-srt-server-docs/es/faq.html) · [EN](https://streamrus.github.io/onpremise-srt-server-docs/en/faq.html)
- **Manuales completos en Markdown:** [Índice en español](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/md/index.html) · [English manual index](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/md/index.html) · [Instalación ES](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/md/installacion.html) · [Installation EN](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/md/installation.html)
- **API REST:** [Resumen ES](https://streamrus.github.io/onpremise-srt-server-docs/es/api.html) · [Overview EN](https://streamrus.github.io/onpremise-srt-server-docs/en/api.html) · [Manual completo ES](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/md/api-rest.html) · [Full manual EN](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/md/api-rest.html)
- **Manuales PDF originales:** [Índice PDF ES](https://streamrus.github.io/onpremise-srt-server-docs/es/manuales/pdf/index.html) · [English PDF index](https://streamrus.github.io/onpremise-srt-server-docs/en/manuals/pdf/index.html)
- [Licencia de la documentación](LICENSE-DOCS.md)

El sitio publicado de documentación se aloja en GitHub Pages. Los archivos fuente de documentación de este repositorio están en `docs/`; utiliza los enlaces publicados anteriores, sin asumir que Pages se sirve directamente desde esa carpeta.

---

**Disclaimer / Aviso:** This repository contains documentation only; the proprietary software is licensed and distributed separately. / Este repositorio contiene solo documentación; el software propietario se licencia y distribuye por separado.
