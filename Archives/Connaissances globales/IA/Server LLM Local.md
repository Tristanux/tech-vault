Comment charger et utiliser les modèles en local.
Les options les plus vues sont : 
- llama.cpp
- Ollama
- LM Studio
# llama.cpp

Impossible de faire tourner llama.cpp avec docker, il ne détecte pas le GPU, je pense que Fedora fait encore des siennes... Il y a bien une version dispo via le package manager, mais elle est datée et n'arrive pas à faire tourner les modèles récents.

Pas le choix, faut build depuis la source, pas idéal parce que c'est plus compliqué et moins facile à tenir à jour.
Pas réussi avec ROCm, j'ai galéré à build et il échoue quand même, c'est très instable, Vulkan est recommandé, les légères pertes de perfs sont clairement compensées par la stabilité et l'activité de la communauté (le plus simple serait d'avoir un GPU NVIDIA).

## Build
### Vulkan

1. Récupérer et installer le [SDK Vulkan](https://vulkan.lunarg.com/doc/sdk/1.4.350.1/linux/getting_started.html) 
2. Préparer toutes les variables d'environnement `source ~/vulkan/1.4.350.1/setup-env.sh`
3. Clone/pull le projet llama.cpp : `git clone/pull https://github.com/ggml-org/llama.cpp.git`
4. Build le projet (**attention au build précédent** ): `cmake -B build_DATE -DGGML_VULKAN=1 && cmake --build build_DATE --config Release -j 12`
5. Ajouter le répertoire bin généré au PATH *.bashrc* : `export PATH="$PATH:/home/tle/llama.cpp/build_DATE/bin"`

cmake -B build_11_06 -DGGML_VULKAN=1 && cmake --build build_11_06 --config Release -j 12

### ROCm

**INSTABLE, INUTILISABLE**

[Guide officiel](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md#hip).
1. Installer [ROCm](https://rocm.docs.amd.com/projects/install-on-linux/en/latest/install/quick-start.html#rocm-install-quick) (rocminfo)
2. Config ROCm pour mon GPU Radeon RX 6700 XT (pas officiellement supporté, il faut le forcer avec des variables d'env) :
	- env HSA_OVERRIDE_GFX_VERSION=10.3.0
	- env HSA_ENABLE_SDMA=0
	- env HIP_VISIBLE_DEVICES=0 (pas sûr pour celui là)
3. Trouver [le backend](https://llvm.org/docs/AMDGPUUsage.html#processors) : "gfx1030" pour moi
4. Build le projet
```shell
HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -R)" \
    cmake -S . -B build_rocm_DATE -DGGML_HIP=ON -DCMAKE_BUILD_TYPE=Release \
    && cmake --build build --config Release -- -j 16
```


## Lancement routeur llama.cpp

```shell
llama-server \
    --models-preset ~/models/mconf.ini \
    --port 2369
```
Pour servir en dehors de la machine `--host 0.0.0.0`
Ou alors utilitaire custom dans *~/.local/bin* : `llm-server`
## Conf routeur

[Doc officielle.](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md#model-presets)

**Voir ~/models/mconf.ini pour le vrai fichier, ici pour info !**
```ini
[*]
# Global defaults
load-on-startup = false
flash-attn = on 
ngl = 99
# Context : 32k minimal, 64k honorable, 128k big conversations, 256k complex code.
# Agents cost more! Try to use smaller context as a principle, to save on power.
ctx-size = 32000
batch-size = 2048
ubatch-size = 1024
ctk = q8_0
ctv = q4_0
no-mmap = true
# mlock = 1 # OK when benching, fails when starting with server
cache-reuse = 256
threads = 14
jinja = true
metrics = true
sleep-idle-seconds = 600
models-max = 1


# -------------------------------------------------------------------------------
# Qwen
# -------------------------------------------------------------------------------

# Medium Qwen 3.5 9B dense model, fine tuned with Claude Opus data, general, medium power, big context, vision
[qwen3.5-9B-Flash-Vision]
model = /home/tle/models/Jackrong/Qwen3.5-9B-DeepSeek-V4-Flash-MTP-GGUF/Qwen3.5-9B-DeepSeek-V4-Flash-MTP-Q4_K_S.gguf
ctx-size = 128000 # Max 212000 
# Multimodal, ~1.2Gb VRAM
mmproj = /home/tle/models/Jackrong/Qwen3.5-9B-DeepSeek-V4-Flash-MTP-GGUF/Qwen3.5-9B-DeepSeek-V4-Flash-MTP-mmproj-F32.gguf
# MTP, better model, ~1.5Gb VRAM
# spec-type = draft-mtp
# spec-draft-n-max = 2
# Oficially recommanded sampling for general tasks
temp = 1.0
top-p = 0.95
top-k = 20
min-p = 0.0
presence-penalty = 1.5
repeat-penalty = 1.0

#[...]

# Big Qwen 3.6 35B A3B MoE model, powerful & slow, for coding and deep think with medium context
[qwen3.6-35B-A3B-Code]
model = /home/tle/models/Jackrong/Qwopus3.6-35B-A3B-v1-MTP-GGUF/Qwopus3.6-35B-A3B-v1-MTP-Q4_K_M.gguf
n-cpu-moe = 24 # 24 - 64k context, 25 - 92k, 26 - 128k
ctx-size = 64000 # Max 128000
# Multimodal, 1.5Gb VRAM
# mmproj = /home/tle/models/Jackrong/Qwopus3.6-35B-A3B-v1-MTP-GGUF/mmproj-Qwen3.6-35B-A3B-BF16.gguf
# MTP, better model, ~500Mb VRAM
spec-type = draft-mtp
spec-draft-n-max = 2
# Oficially recommanded sampling for coding + thinking
temp = 0.6
top-p = 0.95
top-k = 20
min-p = 0.0
presence-penalty = 0
repeat-penalty = 1.0

# -------------------------------------------------------------------------------
# Gemma
# -------------------------------------------------------------------------------

#[...]

# Big Gemma, slow, medium context
[Gemma4-26B-A4B]
model = /home/tle/models/unsloth/gemma-4-26B-A4B-it-qat-GGUF/gemma-4-26B-A4B-it-qat-UD-Q4_K_XL.gguf
n-cpu-moe = 12 # 12 - 64k context, 13 - 92k, 14 - 128k
ctx-size = 64000 # Max 128000
; mmproj = /home/tle/models/unsloth/gemma-4-26B-A4B-it-qat-GGUF/mmproj-F32.gguf
spec-draft-model = /home/tle/models/unsloth/gemma-4-26B-A4B-it-qat-GGUF/gemma-4-26B-A4B-it-Q4_0-MTP.gguf
spec-type = draft-mtp
spec-draft-n-max = 2
# Oficially recommanded sampling for Gemma
temp = 1.0
top-p = 0.95
top-k = 64
```


