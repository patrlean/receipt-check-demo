# Receipt Check

Which run costs the least? A small local agent keeps choosing A, even as the cheapest bill moves from B to C.

https://github.com/user-attachments/assets/c8d5c92e-996e-4662-8723-354a1fa9d184

[Open the video](https://github.com/user-attachments/assets/c8d5c92e-996e-4662-8723-354a1fa9d184) · [Download MP4](https://github.com/patrlean/receipt-check-demo/raw/refs/heads/main/Receipt-Check.mp4) · 28 seconds · Silent · No login required

The video runs two versions side by side. Both use Qwen3 0.6B on Apple silicon. The first asks the model to choose a tool and then compare the numbers. The second lets the model select the metric and has Python return the minimum.

| Time | What to watch |
| --- | --- |
| 0:00 | Ask for the lowest bill. B costs less even though it uses more tokens. |
| 0:06 | Rotate the labels on the same bills. The cheapest run is now C. |
| 0:11 | Keep the labels and switch to the fewest tokens. The answer moves to B. |
| 0:17 | Compare the two designs and see examples where the revised agent still picks the wrong metric. |

The recording uses synthetic bills and local inference. Sentry SDK spans were checked in memory for the recorded runs. This is a demonstration of one constrained model on a small comparison task.

Built and recorded with OpenAI Codex.
