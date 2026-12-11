
llama-bench flags
-ngl 99 # --n-gpu-layers, Layers offload GPU, nombre de couches à charger en VRAM
-p 512 # --n-prompt, Nombre de tokens de prompt à traiter
-n 128# --n-gen, Nombre de tokens à générer en retour
-pg 512,128 # Enchainement promp + génération
-b 4096 # --batch-size, Taille de batch logiciel
-ub # --ubatch-size, Taille de batch physique
-ncmoe 20 # --n-cpu-moe, Nombre de layers d'experts à pousser sur le CPU
-t # --threads, Nombre de threads à exploiter (max 24 sur ma machine)
-ctk # --cache-type-k, Datatype clés du cache (compression)
-ctv # --cache-type-v, Datatype valeurs du cache (compression)
-d # --n-depth, Quantité de tokens de contexte chargés

# Qwen3.6 28B A3B (reap)

Threads : 14
Batch : 2048
Ubatch : 1024
CPU MoE : 18/40
Context max : 64000
Context KC cache : k q8_0 v q4_0

```shell
llama-bench \
	-m ~/models/barozp/Qwen3.6-28B-REAP20-A3B-GGUF/Qwen3.6-28B-REAP20-A3B-Q4_K_S.gguf  \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-b 2048 \
	-ub 1024 \
	-t 14 \
	--n-cpu-moe 36,32,28 \
	-ctk q8_0,q4_0 \
	-ctv q4_0 \
	-d 256000
```

**Thinking mode (default):**

- General: `temperature=1.0, top_p=0.95, top_k=20, min_p=0, presence_penalty=1.5`
- Coding/precise tasks: `temperature=0.6, top_p=0.95, top_k=20, min_p=0, presence_penalty=0`

**Non-thinking mode:**

- General: `temperature=0.7, top_p=0.8, top_k=20, min_p=0, presence_penalty=1.5`
- Reasoning tasks: `temperature=1.0, top_p=1.0, top_k=40, min_p=0, presence_penalty=2.0`

# Qwen3.6 35B Claude 4.7

Threads : 14
Batch : 2048
Ubatch : 1024
CPU MoE : 20/40
Context max : 64000
Context KC cache : k q8_0 v q4_0

```shell
llama-bench \
	-m ~/models/mudler/Qwen3.6-35B-A3B-Claude-4.7-Opus-Reasoning-Distilled-APEX-GGUF/Qwen3.6-35B-A3B-Claude-4.7-Opus-Reasoning-Distilled-APEX-I-Compact.gguf \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-b 2048 \
	-ub 1024 \
	-t 14 \
	--n-cpu-moe 20,18,17 \
	-ctk q8_0 \
	-ctv q4_0 \
	-d 64000 \
	--mmap 0
```

# Gemma 4 26B A4B qat (unsloth)

**Lourd pour le PC pendant les benches**

Threads : 14
Batch : 2048
Ubatch : 1024
CPU MoE : 14/30
Context max : 64000
Context KC cache : k q8_0 v q4_0

```shell
llama-bench \
	-m ~/models/unsloth/gemma-4-26B-A4B-it-qat-GGUF/gemma-4-26B-A4B-it-qat-UD-Q4_K_XL.gguf \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-b 2048 \
	-ub 1024 \
	-t 14 \
	--n-cpu-moe 20,18,16 \
	-ctk q8_0 \
	-ctv q4_0 \
	-d 64000 \
	--mmap 0
```

# Gemma 4 12B qat (unsloth)

**Lourd pour le PC pendant les benches, lent avec tout le contexte**

Threads : 14
Batch : 2048
Ubatch : 1024
Context max : 128000
Context KC cache : k q8_0 v q4_0

```shell
llama-bench \
	-m ~/models/unsloth/gemma-4-12b-it-GGUF/gemma-4-12b-it-Q4_K_M.gguf \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-b 2048 \
	-ub 1024 \
	-t 14 \
	-ctk q8_0 \
	-ctv q4_0 \
	-d 256000 \
	--mmap 0
```

**mmproj**
# LiquiAI LFM2.5 8B A1B  (unsloth)

- [x] Checked 08/06/2026 

Context max : 128000
Context KC cache : k q8_0 v q8_0

```shell
llama-bench \
	-m ~/models/LiquidAI/LFM2.5-8B-A1B-GGUF/LFM2.5-8B-A1B-Q4_K_M.gguf \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-ctk q8_0 \
	-ctv q8_0 \
	-d 128000 \
	--mmap 0
```

Tuning recommandé :

- `temperature: 0.2`
- `top_k: 80`
- `repetition_penalty: 1.05`

### Gemma 4 E4B quat (unsloth)

Fait ramer sur bench a max token (131k), réduit à 64k.

Context max : 64000
Context KC cache : k q8_0 v q8_0

```shell
llama-bench \
	-m ~/models/unsloth/gemma-4-E4B-it-qat-GGUF/gemma-4-E4B-it-qat-UD-Q4_K_XL.gguf \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-ctk q8_0 \
	-ctv q8_0 \
	-d 64000 \
	--mmap 0
```

**mmproj**

### Qwen3.5 9B Deepseek V4 Flash

Fait ramer sur bench a max token (131k), réduit à 64k.

Context max : 256000
Context KC cache : k q8_0 v q8_0

```shell
llama-bench \
	-m ~/models/Jackrong/Qwen3.5-9B-DeepSeek-V4-Flash-GGUF/Qwen3.5-9B-DeepSeek-V4-Flash-Q4_K_M.gguf \
	-ngl 99 \
	-p 512 \
	-n 128 \
	-ctk q8_0 \
	-ctv q8_0 \
	-d 256000
```

**mmproj**
