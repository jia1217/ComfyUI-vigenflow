# ComfyUI-vigenflow

Generate and edit images, upscale them, or make videos from text and images on an **AMD Ryzen AI NPU**
in ComfyUI. The nodes use [VigenFlow v0.2.5](https://github.com/jia1217/vigenflow/releases/tag/v0.2.5)
on **Ubuntu** and [v0.2.2](https://github.com/jia1217/vigenflow/releases/tag/v0.2.2) on **Windows**.

This update (Ubuntu) adds:

- **MiniMax-H3-Image**: large, detailed images of about 4 to 16 megapixels, and editing with one or two
  images. Its license grants no rights in the US, the EU, the UK or South Korea unless MiniMax gives you one;
  see [Model licenses](#model-licenses).
- **Longer prompts**, up to each model's official limit. MOSS-Image-SFT no longer fails above 512 tokens.
- **FLUX.2 images change:** FLUX.2 Klein 4B now uses the official prompt template, so the same prompt and seed
  give a different image than before.

Existing workflows still work. The first run after updating downloads the new engine (about 72 MB); the
weights you already have are reused. Restart ComfyUI and refresh your browser after updating.

### 🖼️ Text-to-Image

| Model | Model ID | Denoising steps | Time per image | Windows | Ubuntu |
| --- | --- | ---: | ---: | :---: | :---: |
| **FLUX.1-schnell** | `flux1-schnell` | 4 | 18.2 s | ✅ | ✅ |
| **FLUX.2-klein-4B** | `flux2-klein-4B` | 4 | 7.7 s | ✅ | ✅ |
| **Krea 2 Turbo** | `krea2-turbo` | 8 | 42.4 s | ✅ | ✅ |
| **Z-Image-Turbo** | `z-image-turbo` | 4 or 8 | 16.8 s (4 steps) | ✅ | ✅ |
| **Qwen Image 2.1 Turbo** | `qwen-image-2.1-turbo` | 8 | 30.1 s | ✅ | ✅ |
| **FLUX.3 image klein** | `flux3-image-klein` | 16 | 29.4 s | ✅ | ✅ |
| **MOSS-Image-SFT** | `moss-image-sft` | 4 | 12.6 s | ✅ | ✅ |
| **Ideogram 4.6 dev** | `ideogram-4.6-dev` | 1, 4, 8 or 12 | ~56 s (12 steps) | ✅ | ✅ |
| **Ming-Image 0.2 Design** | `ming-image-0.2` | 12 | ~45 s | — | ✅ |
| **MiniMax-H3-Image** | `minimax-h3-image` | 6 | ~60 s (2048 × 2048) | — | ✅ |

### ✏️ Image-to-Image (Editing and Upscaling)

| Model | Model ID | Denoising steps | Time per image | Windows | Ubuntu |
| --- | --- | ---: | ---: | :---: | :---: |
| **FLUX.2-klein-4B Edit** | `flux2-klein-4B-edit` | 4 | 17.2 s | ✅ | ✅ |
| **Qwen Image 2.1 Turbo Edit** | `qwen-image-2.1-turbo-edit` | 8 | 41.6 s | ✅ | ✅ |
| **FLUX.3 image klein Edit** | `flux3-image-klein-edit` | 16 | 65.8 s | ✅ | ✅ |
| **Ideogram 4.6 dev Edit** | `ideogram-4.6-dev-edit` | 1, 4, 8 or 12 | ~70 s (12 steps) | ✅ | ✅ |
| **Ming-Image 0.2 Design Edit** | `ming-image-0.2-edit` | 12 | ~93 s | — | ✅ |
| **MiniMax-H3-Image Edit** | `minimax-h3-image-edit` | 6 | ~115 s (2048 × 2048) | — | ✅ |
| **SeedVR2-3B** (upscaling) | `seedvr2-3B` | 1 | 5.3 s | ✅ | ✅ |
| **Kandinsky ImageSR 2.0** (×1, ×2, ×4) | `kandinsky-imagesr-2.0` | 1 | ~5 s (1024 × 1024 output) | — | ✅ |

### 🎬 Text-to-Video and Image-to-Video

| Model | Model ID | Denoising steps | Time per video | Windows | Ubuntu |
| --- | --- | ---: | ---: | :---: | :---: |
| **LTX-Video 2B** (0.9.8 distilled) | `ltx-video-2B` | 10 | ~72 s (1216 × 704, 121 frames) | ✅ | ✅ |
| **Wan2.2 5B** | `wan2.2-5B` | 4 | ~34 s (768 × 448, 49 frames); ~3 min 45 s (1280 × 704, 121 frames) | — | ✅ |
| **MiniMax H3** (with sound) | `minimax-h3` | 4 | ~7 min (1024 × 576, 124 frames) | ✅ | ✅ |

Times are from VigenFlow on Ubuntu. Image results use 1024 × 1024 pixels, one reference for editing
and the default `turbo4` LoRA for MOSS. The Ideogram, Ming-Image and video figures are end-to-end
estimates from the release notes, and so is the Kandinsky figure (output size; 4096 × 4096 takes about
110 s). The Ming-Image, MiniMax-H3-Image and Wan2.2 figures include loading the model. Ming-Image, MiniMax-H3-Image,
Wan2.2 and Kandinsky are not in the ComfyUI node on Windows yet. The other image figures are Beta 7 medians over three runs, excluding model loading.
See [benchmark settings](https://github.com/jia1217/vigenflow/blob/main/docs/performance.md#comparison-settings)
and [model loading in ComfyUI](#behaviour).

## Requirements

| | Ubuntu | Windows |
|---|---|---|
| System | Ubuntu 24.04 (x86-64) | Windows 11 (x86-64) |
| Processor | Ryzen AI with an XDNA 2 NPU | Ryzen AI with an XDNA 2 NPU and AVX-512 |
| NPU driver | AMD XRT 2.21+ with the amdxdna driver (`/dev/accel/accel0`) | AMD NPU driver ("NPU Compute Accelerator Device" in Device Manager) |
| Libraries | Boost.ProgramOptions 1.83: `sudo apt install libboost-program-options1.83.0 curl` | none: the release ships its DLLs |
| VigenFlow engine | `vgf_0.2.5_ubuntu_amd64.zip` (about 72 MB) | `vgf_0.2.2_windows_amd64.zip` (about 84 MB) |
| Video | `ffmpeg` with H.264: `sudo apt install ffmpeg` | none: the release ships `ffmpeg.exe` |

The node picks the engine for your system, downloads it from the VigenFlow release
([v0.2.5](https://github.com/jia1217/vigenflow/releases/tag/v0.2.5) on Ubuntu,
[v0.2.2](https://github.com/jia1217/vigenflow/releases/tag/v0.2.2) on Windows) on first use and
checks its SHA256. It also checks the NPU and libraries and says what is missing. Any ComfyUI
install works: a git clone with a virtual environment, the Windows portable build or ComfyUI
Desktop. ComfyUI's own PyTorch nodes can run on the CPU (`--cpu`); the VigenFlow nodes always use the NPU.

## Quick Start

1. Clone into your ComfyUI custom nodes folder.

   Ubuntu:

   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/jia1217/ComfyUI-vigenflow.git
   ```

   Windows (PowerShell or Command Prompt; for ComfyUI Desktop the folder is
   `Documents\ComfyUI\custom_nodes`):

   ```bat
   cd ComfyUI\custom_nodes
   git clone https://github.com/jia1217/ComfyUI-vigenflow.git
   ```

2. Start (or restart) ComfyUI, with the start script below or as you usually do. On first use the
   node downloads the VigenFlow engine into `ComfyUI-vigenflow/engine/`. ComfyUI-Manager installs it
   right away; to do that by hand, run `python install.py` in this folder.

3. Open http://127.0.0.1:8188, then **Templates → Extensions → ComfyUI-vigenflow** and choose
   **vigenflow_text_to_image** or **vigenflow_image_edit** (it edits ComfyUI's `input/example.png`;
   add a Load Image node to Edit Prompt's `image_2` for a second reference), **vigenflow_upscale**,
   **vigenflow_image_sr** (Kandinsky ImageSR 2.0, ×2 of `input/example.png`) or
   **vigenflow_text_to_video** (an MP4 through ComfyUI's Save Video node)
   (or drag [`example_workflows/vigenflow_text_to_image.json`](example_workflows/vigenflow_text_to_image.json)
   onto the canvas), pick a model and click **Run**. The node prepares weights on first use in
   `ComfyUI/models/vigenflow/<model>/`. Watch progress in the ComfyUI console.
   Ideogram needs about 19 GiB for both generation and editing, and Ming-Image about 23 GB for both.
   LTX-Video needs about 20 GB and Wan2.2 about 14 GB.
   MiniMax H3 converts the official weights locally and needs about 80 GB free.
   MiniMax-H3-Image does too: it reads about 93 GB from Hugging Face and takes 64 GiB, or 41 GB and 24 GiB when
   MiniMax H3 is already installed.

![ComfyUI with the VigenFlow text-to-image workflow](docs/comfyui_layout.jpg)

If you already have an `all_model_weights` folder, set
[`weights_dir`](#settings-vigenflow_settingsjson-optional) before your first run.
Beta 8 LTX weights still work for text-to-video. Starting from an image requires the newer
weight pack with the VAE encoder. For a managed installation the node checks the pack and asks
for license acceptance before downloading the update. For a custom `weights_path`, supply the
updated weights yourself.

## Start scripts

| Ubuntu | Windows |
|---|---|
| `./start.sh` | `start_windows.bat` (double-click, or run it in a terminal) |
| `./start.sh --port 8190` | `start_windows.bat --port 8190` |

Both start ComfyUI with these nodes and `--cpu`; extra arguments go to ComfyUI's `main.py`.
Cloned into `ComfyUI/custom_nodes/`, the script starts that ComfyUI; cloned anywhere else, it
first links this folder into `COMFYUI_DIR/custom_nodes/` (default `~/ComfyUI` on Ubuntu,
`%USERPROFILE%\ComfyUI` on Windows; a directory junction there). It stops if another copy of the
VigenFlow nodes is installed in the same ComfyUI. It uses ComfyUI's `.venv` or `venv` (on Windows
also the portable build's `python_embeded`), else `python3` / `python`; set `COMFYUI_PYTHON` to
choose another. `start_windows.bat` also switches the console to UTF-8 so the NPU progress bars
show correctly. With ComfyUI Desktop, restart the app instead.

## Model licenses

Before downloading a model with its own terms, read the license and enable **accept_license**
on its generation or editing node only if you agree. The switch defaults to off.

| Model and terms | Settings ID |
|---|---|
| [Krea 2 Turbo](https://huggingface.co/krea/Krea-2-Turbo) | `krea2_turbo` |
| [Qwen Image 2.1 Turbo](https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo) | `qwen_image_2_1_turbo` |
| [FLUX.3 image klein](https://huggingface.co/black-forest-labs/flux-3-image-klein) | `flux3_image_klein` |
| [Ideogram 4.6 dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | `ideogram_4_6_dev` |
| [LTX-Video](https://huggingface.co/Lightricks/LTX-Video) | `ltx_video_2B` |
| [MiniMax H3](https://huggingface.co/MiniMaxAI/MiniMax-H3) | `minimax_h3` |
| [MiniMax-H3-Image](https://huggingface.co/MiniMaxAI/MiniMax-H3-Image) | `minimax_h3_image` |

Review the [MiniMax H3 territory restrictions](https://platform.minimax.io/h3-license) before use.
MiniMax-H3-Image has its own license with the same restrictions; [ask MiniMax for a license](https://platform.minimax.io/console/license)
if you are in the US, the EU, the UK or South Korea.
To record acceptance across workflows, add only the IDs you agree to under `accept_licenses` in
`vigenflow_settings.json` and restart ComfyUI.

## Nodes (category NPU)

| Node | Use |
|---|---|
| **VigenFlow: Text to Image (NPU)** | Model, prompt, size, steps, seed and LoRA; returns the image and shows the runtimes |
| **VigenFlow: Upscale (NPU)** | SeedVR2 3B: an image to a square `upscaling_size` (16–2048); the input is center-cropped to a square first |
| **VigenFlow: Image SR (NPU)** | Kandinsky ImageSR 2.0: `scale` ×1 (enhance), ×2 or ×4 at the image's own size and aspect ratio, up to 4096 pixels per side; `strength` 0–8 (default 4): lower stays closer to the input, higher adds more detail. A batch is upscaled image by image |
| **VigenFlow: Text / Image to Video (NPU)** | LTX-Video 2B, Wan2.2 5B or MiniMax H3 with optional frame inputs. Connect the VIDEO output to Save Video. |
| **VigenFlow: Image Edit (NPU)** | `edit_input` (or `references` / one `image` plus its own prompt box); the same controls |
| **VigenFlow: Edit Prompt** | The edit prompt and its images in one node: connect a Load Image node (each reference its own node) to `image_1`–`image_4`; one wire to `edit_input`, and `image` (the first) for Compare Images |
| **VigenFlow: Reference Images** | The edit images in one node: four load-image cells (click or drop an image on a cell; **upload images** takes several files in order), or pick from the `image_1`–`image_4` lists, and/or `images` from other nodes; one wire to `references`, and `image` (the first) for Compare Images |
| **VigenFlow: Prompt** | A prompt box; connect to `prompt_text` (one prompt can feed several models) |
| **VigenFlow: Image Size** | Aspect ratio and size; connect `image_size` |
| **VigenFlow: Edit Output Size** | The edit output size with the VigenFlow Studio's options `keep_ratio` and `match_input`; connect `image_size` |
| **VigenFlow: Compare Images** | `before` and `after` with a slider: move the mouse over it (works in the classic node display) |
| **VigenFlow: Load LoRA** | One LoRA of one model with its strength; chain several into `lora_stack` |
| **VigenFlow: Save Image** | Saves to `output_dir` from `vigenflow_settings.json`, else ComfyUI's output folder |

### Image settings

Choose an aspect ratio and a preset, or select **Custom** to set width and height in multiples of 16.
The range is 16–2048 pixels per side, starting at 64 for FLUX.3 and 256 for Ideogram. MiniMax-H3-Image takes
512–4736 in multiples of 32; the presets above 2048 are only for it.
Set `steps` to 0 for the model default. **live_preview** shows intermediate images while denoising.
Disable it to skip previews. For **keep_denoising**, see [Behaviour](#behaviour).

**Ideogram 4.6 dev** defaults to 12 steps and also accepts 1, 4 or 8. The maximum aspect ratio is 6∶1.
Use **Image Edit** for 1–10 reference images. Each reference uses a 32-pixel grid with at least
256 pixels per side and one token per 32 × 32 block. Auto fits the set into 20,480 tokens.
Generation and editing share weights and use no LoRA.

**Ming-Image 0.2 Design** (Ubuntu) uses 12 steps and no LoRA. For a transparent background, start the prompt with
`RGBA, 4-channel, transparent background`. The result keeps its transparency, and Save Image writes a
transparent PNG. The model sometimes leaves the area around a poster or logo transparent without being asked.
**Image Edit** takes one image and makes up to 1.1 megapixels: with `keep_ratio` or `match_input` the node
scales a larger size down to fit. Generation and editing share weights.

**MiniMax-H3-Image** (Ubuntu) uses 6 steps and no LoRA. Choose 2048 × 2048 or larger, up to 16.8 megapixels: the
default 1024 × 1024 works, but the model wasn't made for small images. Describe the image in detail, in English.
**Image Edit** takes one or two images. Call them `<Picture 1>` and `<Picture 2>` in the prompt, and describe the
whole result. Generation and editing share weights. The model reads its weights from the disk during the whole run,
so keep them on a fast SSD.

### Video settings

Open the text-to-video template. Connect a Load Image node to `first_image` to start from an image,
or leave it disconnected for text-to-video. All models use dimensions in multiples of 32.
Set `num_frames` to 0 to use `seconds`.

- **LTX-Video 2B** takes 256–1280 pixels per side at 1–60 fps. It rounds the duration to the nearest
  8k + 1 frames from 9 to 121. Its default is 1216 × 704 at 30 fps.
- **Wan2.2 5B** (Ubuntu) takes 448–1280 pixels per side at 24 fps, and rounds the duration to the nearest
  4k + 1 frames from 5 to 121 (5 seconds). Sizes with more pixels than 1280 × 704 allow slightly fewer frames.
  Start with 768 × 448, which is much faster than 1280 × 704.
- **MiniMax H3** takes 256–1024 pixels per side at 24 fps. Start with 1024 × 576 and 5 seconds.
  It rounds up to 17k + 5 frames from 124 to 345, with a lower maximum at larger sizes.
  Use `last_image` for an ending frame and `sound` and `music` to describe the audio.

### Model details

**MOSS-Image-SFT** takes its steps and CFG from its LoRAs, so leave `steps` at 0:

| LoRA | Steps | CFG |
|---|---:|---:|
| none chosen: the default `turbo4` | 4 | 1 |
| `turbo4` | 4 | 1 |
| `dmd8` (set its strength to 0.7, 23.6 s in one run) | 8 | 1 |
| none chosen and `steps` set to 50: no LoRA (about 4.5 minutes) | 50 | 3 |

Use `turbo4` or `dmd8`, not both. If you choose only other LoRAs, MOSS uses 50 steps and CFG 3; to keep it
fast, add `turbo4` or `dmd8` to the same Load LoRA chain. Each of the two downloads (1.2 GB) on first use.

**Qwen-Image 2.1 Turbo Edit** uses the Qwen-Image 2.1 Turbo weights (and the same license,
see Model licenses) and takes up to 10 references within 16,384 reference tokens: connect
image_1–image_4 on Edit Prompt and more through its `references` input (VigenFlow: Reference Images).

**FLUX.3 image klein Edit** uses the FLUX.3 image klein weights (and the same license) and takes
up to 10 references with no token budget. The worker resizes them itself, as the official FLUX.3
pipeline does: one reference to at most 4 megapixels, several to at most 1024 × 1024 each. The
node lists, for each reference, the size FLUX.3 uses and its tokens. Both FLUX.3 models
take LoRAs, from the folder `flux3_image_klein`. The engine's own FLUX.3 LoRAs differ between
Ubuntu and Windows.

**Editing output size** (on Image Edit, or from Edit Output Size), as in the VigenFlow Studio:
`keep_ratio` (default on) fits the first image's shape inside the chosen size (1024 × 1024 →
long side 1024); `match_input` uses the image's own size (up to 2048); with both off the
chosen size is used as is. `size_from_image` (default 1, the image being edited) picks which
image keep_ratio and match_input use. Each reference keeps its own size (as in the VigenFlow Studio):
`input_limit` (Auto = 2048, or 512 / 1024 / 2048) only scales down references whose long edge is
larger, and sides are rounded down to multiples of 16. Auto also keeps the total within the model's
reference token budget (`reference_token_limit` in `models.json`; FLUX.2 Edit 65,536, which four
2048 × 2048 references fill exactly), reducing larger references first. Except for Ideogram, each 16 × 16 block is one token, so smaller
references edit faster. FLUX.2 Klein 4B Edit uses the FLUX.2 Klein 4B weights (no extra download) and
its LoRAs (folder `flux2_klein_4B`).

## LoRAs

Set **Load LoRA**'s `model` to the generator's model; `lora_name` lists only that model's LoRAs:
the ones the engine ships with (downloaded on first use) and your own `.safetensors` files in
`ComfyUI/models/loras/<id>/`:

| Model | id (folder name) |
|---|---|
| FLUX.2 Klein 4B | `flux2_klein_4B` |
| FLUX.1 Schnell | `flux1_schnell` |
| Krea 2 Turbo | `krea2_turbo` |
| Qwen-Image 2.1 Turbo | `qwen_image_2_1_turbo` |
| Z-Image Turbo | `z_image_turbo` |
| FLUX.3 image klein and its Edit model | `flux3_image_klein` |
| MOSS-Image-SFT | `moss_image_sft` |

To delete one of your files, delete it from that folder and reload the page.

**Your own LoRA list.** For names, default strengths, trigger words or downloads, or to remove
one of the engine's LoRAs from the list, create `ComfyUI/models/loras/<id>/loras.jsonc`:

```jsonc
{
  "hide": ["Wall Street Journal Style"],          // engine LoRAs to leave out of the list
  "loras": [                                      // your own entries
    { "name": "My Style", "file": "my_style.safetensors", "scale": 0.8,
      "trigger": "my style", "source": "https://huggingface.co/<user>/<repo>" }
  ]
}
```

`file` is relative to that folder (or absolute); with a `source`, a missing file is downloaded
on first use. An entry with an engine LoRA's name replaces it. Reload the page after editing.
Do not edit `engine/.../loras.jsonc`: the node rebuilds it from the release list and this file.

Each LoRA keeps its own strength. LoRAs of different models cannot be mixed in one stack.
Include a LoRA's trigger words in the prompt (they are printed in the console).

## Behaviour

- One model runs at a time; the NPU takes one job. Several generator nodes in a graph run one
  after another.
- **keep_denoising on (the default, Ubuntu):** the model's run.exe keeps its denoising weights
  loaded after an image or video, so the next one with the same model, size and LoRAs skips that loading
  (and, with the same prompt, the text encoder too). A video must also have the same length and frame rate.
  It holds about 5–15 GB of RAM for an image model, 3 GB for LTX-Video and 7 GB for Wan2.2 until you use
  another model, size or LoRA choice, turn the switch off, or stop ComfyUI. All models except
  FLUX.3 image klein Edit, MiniMax H3 and MiniMax-H3-Image support it. Kandinsky ImageSR keeps one worker for every
  input size, scale and strength (about 11 GB of RAM). Wan2.2 peaks about 5 GB higher with the switch on
  (18 GB instead of 13 GB at 768 × 448), so turn it off if a large video runs short of memory.
- **keep_denoising off, and on Windows:** each image starts the model's run.exe, loads the model,
  generates and releases it, so the NPU and RAM are free between images. Loading adds time to
  every image: 8–10 s at 1024 for FLUX.2 on Ubuntu, 15–55 s depending on the model on Windows.
- Windows: the first time a model's weights are opened, Microsoft Defender may scan them, which
  can make that first load take minutes. Later loads are normal.
- Another NPU job (for example the VigenFlow server or Studio) can make the run fail
  (`CREATE_HWCTX ... err=-22` on Ubuntu, `0xc01e0009` on Windows); queue the image again when it
  has finished.
- Cancel in ComfyUI stops the run or the download.
- Peak RAM of the model process is printed for each image: about 8 GB for FLUX.2, up to 18 GB
  for Krea 2.
- The video models need `ffmpeg` on Ubuntu (`sudo apt install ffmpeg`); the node reports missing dependencies.

## Settings (`vigenflow_settings.json`, optional)

| Key | Default |
|---|---|
| `accept_licenses` | `[]`: ids of models whose license you accept |
| `output_dir` | ComfyUI's output folder (used by VigenFlow: Save Image) |
| `weights_dir` | `ComfyUI/models/vigenflow` |
| `engine_dir` | `ComfyUI-vigenflow/engine/<version>` |
| `models` | Per-model changes, for example `{"Z-Image Turbo": {"weights_path": "/data/z_image_turbo"}}` |

Paths are absolute or relative to this folder. On Windows write them with `/` or doubled `\\`
(JSON), for example:

```json
{ "weights_dir": "C:/VigenFlow/all_model_weights" }
```

Restart ComfyUI after changing this file.

**Without internet access**, download the engine zip for your system from the release
([v0.2.5](https://github.com/jia1217/vigenflow/releases/tag/v0.2.5) for Ubuntu,
[v0.2.2](https://github.com/jia1217/vigenflow/releases/tag/v0.2.2) for Windows) on another computer and
install it from that copy (the SHA256 is still checked):

```bash
VIGENFLOW_ENGINE_ZIP=/path/to/vgf_0.2.5_ubuntu_amd64.zip python install.py
```

```powershell
$env:VIGENFLOW_ENGINE_ZIP = "C:\Downloads\vgf_0.2.2_windows_amd64.zip"; python install.py
```

## Test without ComfyUI

In this folder, with ComfyUI's Python (it needs no other packages):

```bash
python install.py
python worker.py --list
python worker.py --model "FLUX.2 Klein 4B" --prompt "a red fox in the snow" --output fox.png
```

`--list` shows each model and its run.exe; the last line generates one image and prints its
timings and peak RAM.

## License

The ComfyUI-vigenflow source code is licensed under the [Apache License 2.0](LICENSE).

Each model and LoRA keeps its original license. See VigenFlow's
[MODEL_LICENSES.md](https://github.com/jia1217/vigenflow/blob/main/MODEL_LICENSES.md) for each model.
