# easyeffect-config

EasyEffects presets and impulse responses (IRS) from my desktop (EasyEffects 8.3.3, PipeWire).

| Dir | Install to |
|---|---|
| `output/` | `~/.local/share/easyeffects/output/` |
| `input/`  | `~/.local/share/easyeffects/input/` |
| `irs/`    | `~/.local/share/easyeffects/irs/` |

```sh
git clone git@github.com:muhajirinlpu/easyeffect-config.git
cd easyeffect-config
for d in output input irs; do mkdir -p ~/.local/share/easyeffects/$d && cp -n $d/* ~/.local/share/easyeffects/$d/; done
```

`LoudnessCrystalEqualizer*.json` come from [Digitalone1/EasyEffects-Presets](https://github.com/Digitalone1/EasyEffects-Presets).
