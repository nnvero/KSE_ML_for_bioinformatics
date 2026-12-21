# Practical 13: segmentation and detection of biological images

## The task for the models

For this task, I chose segmentation for the confocal image of cells
(`confocal.tif`) and the organoid image (`organoid.png`). I wanted to see
whether the model could separate cells and identify the shape of the organoid and preferably its morphology.

For detection, I used the plate image (`plate.jpg`) and the microscopy image `thats not a bug, we have some cells in there.tif`. Here I expected to
see bounding boxes around the plate and individual colonies, and around
individual cells in the second image.

## The models

I found both models on Hugging Face. For segmentation, I chose
[micro-SAM ViT-B for light microscopy](https://huggingface.co/jax-image-tools/microsam-vit-b-lm-onnx).
It takes an image and a prompt, such as a point or a box, and predicts a mask
for the selected object. For detection, I chose
[Grounding DINO base](https://huggingface.co/IDEA-Research/grounding-dino-base),
which uses a text prompt such as “a cell” to predict bounding boxes.

Initially, I thought that the segmentation result might be poor because the
model was not designed for biological images. After checking, I found that this
is **not** the case: micro-SAM is an adaptation of Segment Anything for
microscopy, and the `vit_b_lm` model is intended for cells and nuclei in light
microscopy. The developers describe models fine-tuned on microscopy datasets,
including fluorescence and phase-contrast images ([micro-SAM documentation](https://github.com/computational-cell-analytics/micro-sam/blob/master/doc/finetuned_models.md)).
This does not guarantee that the model will work equally well on images for my task.

Grounding DINO is a general-purpose, text-guided object detector, not a model designed specifically for microscopy. Its developers list general object-detection and image–text datasets, including
COCO, Objects365 and Open Images, for the base model
([Grounding DINO repository](https://github.com/IDEA-Research/GroundingDINO#luggage-checkpoints)). Microscopy images and small colonies may therefore look quite different from
many objects it has learned to detect.

## Segmentation results

### Confocal cells

I find this result difficult to interpret. The output shows colored masks over
some regions of the image, but it does not clearly separate every cell. Some
masks look as if they cover only part of a cell or extend into a neighboring
region, so I would not use them to count cells or measure individual cells.

Some cells were not prompted at all, and the result also depends on whether each point was placed inside the intended cell. The model outputs an estimated mask-quality score, but without annotated masks I can not tell how accurate these segmentations are.

### Organoid

The organoid result looks more successful to me. I gave the model a box around
the organoid, and the predicted mask covers most of its visible outline. A predicted IoU is **0.931**, although this is the model's own
estimate, so we can not know how accurate is it compared to reference annotation.

I expected the result to give more insight into the organoid's morphology, so
at first I was disappointed that it mainly highlighted the whole structure.
But the task given to the model was to segment the object, so, probably, such outcome should have been expected. The resulting mask could be used in a
separate analysis to measure features such as area, but not the tissues or morphological structures.

## Detection results

### Plate and colonies

For the plate I used the prompt **“a petri dish. a bacterial colony.”** The
model returned four overlapping candidate boxes: two labeled as a petri dish
and two as a bacterial colony. It seems to recognize the general area of the
plate, but the “colony” boxes also cover large areas containing multiple
colonies rather than one box around each colony.

I would call this a partial success if the goal was simply to locate the plate.I intended to count the colonies, so for my selected tesk this model does not provide a meaningful solution.

### Microscopy image

For the other microscopy image, I used the prompt **“a cell.”** The model
returned one box labeled “a cell” with a score of **0.477**, but the box covers
almost the whole image, where many cells are visible. It therefore did not
detect the cells individually. It may have associated the image region with the
prompt, but it is not useful for counting cells in this form.

## Conclusion

Overall, the results were mixed. Micro-SAM outlined the organoid reasonably
well, but the confocal result was difficult for me to interpret and did not
give an automatic segmentation of all cells. Grounding DINO located broad
regions but did not separate the individual colonies or cells I wanted to
detect.

I think the difference between **finding an object or region** and **analyzing
or counting individual biological structures** is important here. As a next
step, I would try better point and box prompts or an automatic
microscopy-specific segmentation workflow for the cells, and a colony/cell
detector adapted to similar images for counting.