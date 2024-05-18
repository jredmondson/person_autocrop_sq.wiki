# Overview

This implementation of the person_autocrop script is meant to provide a few key differentiators

1. The output is a square, rather than a form-fitting rectangle. This is useful for many vision code bases that work better on squares
1. The output can grow by a percentage, which can be helpful for including other context within the image
1. The input can be cropped before running the person selection. This allows for you to batch images on cctv cameras or fixed cameras to a specific region of the video to exclude unwanted persons or areas of the camera feed that are causing false positive matches with non-persons. The original script is highly susceptible to exporting non-persons and this helps us focus on shaping the input to help it
1. The output is renamed to a `{prefix}_person_0+_{id}.jpg|png|etc` format to avoid conflicts and fit a format we needed for another project

# Arguments

1. Input directory
1. Output directory (usually same as input)
1. Image output type
1. Percent growth of person selector
1. Shape of the image in format `y_min:y_max, x_min:x_max`. Think of the format of splicing in python as a regex has been created to mimic and implement it
