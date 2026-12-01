# Smart Locomotion 清单（candidate-smart-locomotion / v0）

登记日期：2026-11-10。本清单只列出压缩包信息，**未解压、未导入、未复制到 source/ 或 staging/**。

## 工具检查

| 工具 | 结果 |
|---|---|
| 7z / 7za | 不可用：PATH 中无，`C:/Program Files/7-Zip` 不存在 |
| UnRAR.exe / Rar.exe / WinRAR.exe | 不适用（格式为 .7z，不是 RAR） |
| Python py7zr / rarfile | 未安装，按规则不安装 |

结论：**无工具**，无法列出 .7z 内部文件清单、目录结构、扩展名计数或资源前缀统计。以下"内容"项全部标注为"未核实"。

仅做了文件头检查：两个文件的前 6 字节为 7z 签名 `37 7A BC AF 27 1C`，版本字节为 `0 4`，说明文件结构完整可识别为 7z 格式；未做 CRC 校验。

## 文件清单

| 文件名 | 字节数 | 声称的 UE 版本 | 产品版本 | SHA-256 |
|---|---|---|---|---|
| `F:/download/Smart Locomotion/【5.2-5.5】SmartLocomotion.7z` | 337308857 | 5.2–5.5（文件名） | 未核实（文件名未给出产品版本） | pending(体量大,未计算) |
| `F:/download/Smart Locomotion/【5.0-5.1】SmartLocomotion.7z` | 337315971 | 5.0–5.1（文件名） | 未核实 | pending(体量大,未计算) |

合计约 644MB（674624828 字节）。

## 内容概况（未核实）

- 每个包是整个 UE 项目、插件还是仅 Content：**未核实（无工具）**
- `.uplugin` 数量：未核实
- `Source/` C++ 源码：未核实
- SK_/SKM_/ABP_/AM_/BS_/MM_/IK_/CR_ 前缀资源数量：未核实
- Motion Matching（PSD_/PSS_ 等 Pose Search 资源）：未核实
- Mannequin 骨架：未核实
- 说明文件（README/txt/pdf）：未核实；附带的 .url 或其他第三方文件：未核实

## 说明与授权

- 目录中没有任何说明文件（txt/pdf/url），授权与使用限制：**未核实**。
- 文件名仅标注 UE 5.0–5.5 的适配范围，与我方引擎 UE 5.8.4 的兼容性：**未核实**，不能假定可用。
- 来源站点：**未核实**（目录中无来源记录）。

## 待办（需要 7-Zip 或同等工具后再补充）

1. 安装或指定可用的 7z 工具后，仅列清单（`7z l -slt` 等），不解压。
2. 补充上述"内容概况"各项，并在 manifest 的 `dependencies` 中补齐依赖判断。
3. 对两个包计算 SHA-256（当前为 pending）。

## 主会话核验（2026-11-10）

清点补充：tar.exe（bsdtar/libarchive）可读 .7z，两个包各列出 437 条，结构相同：UE 项目（SmartLocomotion.uproject / SmartLocomotion_5_0.uproject），.uasset 356、.umap 1、.ini 4，无 Source/（无 C++ 源码），无 .uplugin。按文件名前缀：BP_ 12、ABP_ 2、BS_ 6、SK_ 4、IK_ 2、CR_ 3；PSD_/PSS_ 文件名为 0，故 Motion Matching 资源未在文件名中出现（说明书称含 Motion Matching，二者不一致，未核实）。上一条 validation_notes 中"无 7z 工具、结构未核实"已被本次清点取代。仍未核实：骨架类型（是否 Mannequin）、对 UE5.8.4 的兼容性（包只标到 5.5）。
