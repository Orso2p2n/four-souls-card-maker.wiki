Cards are saved to the `.fscard` format, which is just a json file under the hood.

References to all the loaded images are stored via the path of the image relative to the fscard file location. This means that moving the images or fscard file will break those references.