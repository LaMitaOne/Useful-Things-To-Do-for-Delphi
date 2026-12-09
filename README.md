# Useful Things To Do (for Delphi) 🧱🚀

Think of this repo as the positive twin to my useless-things repository.
Building cool stuff in Delphi often feels like playing with Lego when you only have five basic gray bricks (TButton, TEdit, TTimer, …). Once you start wrapping modern, lightweight C/C++ libraries—or pushing work onto GPU Compute Shaders—suddenly you have a whole box of crazy new bricks, and completely new ideas start popping up on their own.
This repo is my personal scratchpad & idea list of missing Delphi wrappers, C-API bridges, and GPU compute experiments I want to tackle (or throw into my toolbox) whenever I feel like it.  
Feel free to steal any idea from here! If you build one of these before I get around to it, even better—let me know so I can use it too. 😄  
    
            
[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/LaMitaOne/Useful-Things-To-Do-for-Delphi)    
         
  
## ⚡ Try More With GPU Compute Shaders  
Using a headless 1×1 compute context and SSBOs, you can implement zero-dependency parallel processing across VCL, FMX, or console apps:  

	• In-Memory GPU Database Server & Telemetry Scanning: Keep hot tables pinned in VRAM or scan millions of log lines in under 5 ms.  
	• Local AI / RAG Vector Similarity Search & Anomaly Detection: Run cosine similarity across embeddings or process real-time financial/sensor data without external dependencies.  
	• String Deduplication, DSP & Media Processing: Perform parallel string hashing, audio/signal batch processing, or real-time particle/pixel effects.
  
  
🟢 1. "Done-in-20-Minutes" Candidates (Flat C-API)  
  
Quick-to-implement wrappers using simple C interfaces or direct protocols:  

• Audio & Synthesis:  
     
	• OpenAL Soft: A cross-platform 3D audio API that simulates realistic sound positioning, distance attenuation, and Doppler effects in a 3D space.  
	• FluidSynth: A real-time software synthesizer that generates audio from MIDI note data using SoundFont 2 (SF2) instrument files.  
	• libsndfile: A library for reading and writing a wide variety of uncompressed and lossless audio file formats like WAV, FLAC, and AIFF.  
	• EBU R128: A library that measures perceived audio loudness (LUFS) and True-Peak levels according to international broadcasting standards.  
	• aubio: An audio analysis tool designed to extract musical features like tempo (BPM), beat locations, onsets, and pitch from sound signals.  
	• Opus: A versatile, royalty-free audio codec optimized for ultra-low-latency voice communication and high-quality music streaming.  
	• PortAudio: Ultra-flat C audio I/O libraries (Pa_Initialize, Pa_OpenDefaultStream) for cross-platform microphone capture and low-latency audio playback without Windows driver quirks.      
	• OpenWakeWord (onnxruntime.dll): Open-source, free wake-word detection model (alternative to Porcupine without API keys) that runs continuously on CPU with near-zero load before triggering STT.   
	• Porcupine: An on-device wake-word engine that listens continuously for custom trigger phrases (like "Hey Computer") using minimal CPU resources.  
	
• Hardware & Control:  
    
	• OpenRGB SDK: A network-based protocol that lets your application control and synchronize RGB lighting across different hardware brands without manufacturer bloatware.  
	• HIDAPI / libserialport: Lightweight libraries for communicating directly with USB Human Interface Devices (like controllers or custom buttons) and serial COM ports.  
	
• Data, Compression & Media:  
     
	• LibArchive: A multi-format archive library capable of reading and extracting ZIP, TAR, 7z, and RAR files directly in memory.  
	• Zstandard / LZ4: Modern compression algorithms offering either extremely fast real-time compression speeds (LZ4) or high compression ratios with fast decompression (Zstd).  
	• QOI / WebP: Fast image decoders for the "Quite OK Image" format (which decodes effortlessly into raw pixels) and Google's efficient WebP format.  
	• RNNoise: A lightweight noise suppression library using a recurrent neural network to remove background noise from voice audio in real time.  
	
• 3D & Graphics:  

	• Spout2: A Windows framework that allows applications to share live video frames and GPU textures with each other at zero-copy speed.  
	• Par Shapes: A single-file C library that procedurally generates 3D geometric meshes like spheres, cylinders, toruses, and parametric surfaces.  
	• Clipper2: Fast 2D polygon clipping and offsetting library (union, intersection, difference, inflation) via a clean C-API—great for custom UI hit-testing, 2D physics, or procedural vector shapes.    
  
🟡 2. "1–2 Hour" Candidates (Moderate API Surface)  
  
Slightly larger integrations offering advanced local AI, database, or communication capabilities:  

• AI & Speech:  

	• Whisper.cpp: A high-performance C/C++ port of OpenAI's Whisper model for offline speech-to-text transcription with GPU acceleration via Vulkan.  
	• llama.cpp: A popular inference engine that runs Large Language Models (LLMs) locally on consumer CPUs and GPUs without needing cloud APIs.  
	• ONNX Runtime: A cross-platform inference engine for running pre-trained machine learning models, such as Silero VAD (voice activity detection) or YuNet (face detection).
	• Silero VAD (onnxruntime.dll): Ultra-fast Voice Activity Detection (< 1 ms per audio chunk, ~2 MB model) to detect speech vs. background noise and enable instant barge-in interruption for TTS.  
	• Depth Anything (onnxruntime.dll): Generates real-time 2D-to-3D depth maps from any image or webcam frame on CPU/GPU—great for parallax effects or 3D particle projections.  
	
• Data & Databases:  

	• DuckDB: An in-process SQL OLAP database designed for blazing-fast analytical queries on large datasets like CSV or Parquet files.  
	• lmdb: An ultra-fast, memory-mapped key-value database that reads directly from disk memory with zero-copy overhead.  
	• simdjson: A high-speed JSON parser that uses CPU SIMD instructions to parse gigabytes of JSON data per second.  
	• Tesseract OCR: An optical character recognition engine that extracts readable text from images and scanned documents.  
	
• Connectivity & Audio Processing:  

	• SimpleBLE: A clean, cross-platform library for scanning, connecting to, and exchanging data with Bluetooth Low Energy (BLE) devices.  
	• SoundTouch / Rubber Band: Audio processing libraries that change the playback speed (tempo) or musical pitch of audio independently without distortion.  
	• nng / ZeroMQ: High-performance messaging libraries that simplify building asynchronous networking patterns like publish-subscribe or request-reply.  
	• libusb: A low-level library giving applications direct, cross-platform access to raw USB device endpoints and transfers.  
	
  
🔴 3. "Maybe Later" Candidates (Bigger Effort)  
  
Complex suites requiring extensive bindings, heavier pre-processing, or automated generators:  

	• Dear ImGui: An immediate-mode graphical user interface library widely used for building fast debug tools, overlays, and custom editors.  
	• OpenCV: A massive computer vision library providing thousands of algorithms for real-time image processing, object tracking, and camera calibration.  
	• PaddleOCR: A comprehensive multilingual OCR toolkit powered by deep learning that excels at detecting rotated or complex text layouts.  
	• HarfBuzz: A text-shaping engine that converts Unicode text into properly positioned glyphs, essential for complex scripts like Arabic or ligatures.  
	• Tree-sitter: An incremental parsing system that builds and updates syntax trees for programming languages in real time as code is edited.  
