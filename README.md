# DRX

**Welcome to DRX**  

DRX is a release group active since **January 2025**. We are not a professional group; our releases are created for personal enjoyment and community sharing, with attention to video and audio quality.  

This GitHub repository was created to publish some of the methods we use. If, in the future, DRX ceases activity due to personal reasons or other circumstances, these resources may still be used by others to continue or build upon our work.

---

## Release Policy (January – Early August 2025)

- **WebDL 4K DV HDR**: TrueHD Atmos or DTS-HD audio from Blu-rays was preserved whenever available.  
- **1080p UHD**: Audio was carried over from 4K sources or converted to **Dolby Digital Plus (DDP)** if higher-quality audio was unavailable.  
- **Remux Blu-ray**: Lossless audio (TrueHD Atmos / DTS-HD) was kept when possible; these releases are less common.  

### HDR Handling

- For sources lacking **HDR10+** or **Dolby Vision**, we source matching mastered content from other platforms to inject into the video.  
- If a format does not exist, the existing one is preserved.  
- This applies to WebDL HDR content as well.

### Netflix HDR10+ Support

- **Since March 2025**, we support extracting and injecting HDR10+ from Netflix videos.  
- Netflix HDR10+ uses **AV1**, which standard tools like **hdr10plus_tool** do not support.  
- Our method is publicly available: [Netflix AV1 HDR10+ Extractor](https://github.com/DRX-Lab/Netflix-AV1-HDR10Plus-Extractor).  

### HDR10+ JSON Correction

- For some sources (e.g., iTunes 2021–2022), the HDR10+ JSON can exceed valid limits (>100000), making **hdr10plus_tool** unusable.  
- The **HDR10PLUS JSON Editor** can fix these corrupted JSON files: [HDR10PLUS JSON Editor](https://github.com/DRX-Lab/HDR10PLUS-JSON-EDITOR).

### Chinese Content

- Less frequent but included, such as series or movies from platforms like **iQIYI**.  
- Not all Chinese content uses **AV3A** audio. When AV3A is present, it is usually encoded to **DDP 7.1 or 5.1**.  
- HDR Vivid 4K content is included, but our main focus is **Dolby Vision**.  
- Method used in this section is publicly available:  
  - [AV3A Decoder](https://github.com/DRX-Lab/Av3a-Decoder)

---

## Policy Changes (From August 18, 2025)

- Lossless audio (TrueHD Atmos / DTS-HD) is no longer preserved in video encodes.  
- TrueHD Atmos tracks are now converted to **Dolby Digital Plus Atmos (DDP Atmos)** to ensure consistent and reliable audio across all video releases.  
- **Atmos Encoder** is used for this conversion: [Atmos Encoder](https://github.com/DRX-Lab/Atmos-Encoder)  
- This change applies to encodes.

---

## Community and Acknowledgements

- We actively read feedback on all platforms where our releases are published. This helps us **REPACK**, fix issues, and improve future releases.  
- Special thanks to everyone who has supported DRX since the beginning. Without your support, DRX would not exist.  
- We appreciate contributions that help source content for our releases. Even with programmers in the group, external help is invaluable.  

---
