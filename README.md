# SAM2 MOSEv2 Prompt Pipeline

Notebook `fork-of-notebook5186e64b6b.ipynb` runs SAM2 video segmentation on the MOSEv2 validation input and exports a competition-ready submission.

## Supported Prompts

Select the prompt type with the `PROMPT_TYPE` environment variable before running the inference cell:

```python
import os
os.environ["PROMPT_TYPE"] = "box"
```

Valid values:

| Value | Meaning |
|---|---|
| `click` | Samples `NUM_CLICKS` positive points from each object mask in the first annotated frame. |
| `box` | Builds one bounding box per object from the first annotated frame. |
| `full_mask` | Uses the full object mask from the first annotated frame. |

The current notebook default is:

```python
os.environ["PROMPT_TYPE"] = "box"
```

## Output

The pipeline writes:

```text
/kaggle/working/submission_<PROMPT_TYPE>_chunked.zip
```

Example:

```text
/kaggle/working/submission_box_chunked.zip
```

The ZIP structure is:

```text
<video_id>/00000.png
<video_id>/00001.png
...
```

Each PNG is a single-channel indexed mask: background is `0`, object IDs are `1`, `2`, `3`, ...

## How To Run

1. Add the MOSEv2 validation dataset as Kaggle input.
2. Run setup cells to install SAM2 and load the model.
3. Set `PROMPT_TYPE`.
4. Run the prompt pipeline cell.
5. Download the generated ZIP from `/kaggle/working`.
6. Submit the ZIP to the competition evaluator.

## Evaluation Note

Local J&F evaluation is not included because the public MOSEv2 validation input only exposes the prompt mask, not full-frame ground truth masks. The real J&F score must be computed by the competition website/evaluator.
