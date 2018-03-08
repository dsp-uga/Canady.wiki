## Generating the Output

To save the output: first we save the co-ordinates in form of list from `merged region` variable from the code.

Aligning the coordinates in form of desired format and saving in your given directory.

`jsonString = {'dataset': "03.00.test", 'regions': coordinates}`

`with open('output' + "00.00.test" +'.json', 'w') as f:
    f.write(json.dumps(jsonString))`

The output is generated in the following format:

``[{``

``"dataset": "00.01.test",``

``"regions":``

``[``
``{"coordinates": [ [0, 0], [0, 1] ]},``
``{"coordinates": [ [10, 12], [14, 17] ]}``
``]``

``}]``

## Output Format

• The outermost data structure is a list. This list will contain up to 9 elements, one for each of the test datasets, but it can contain as few as 1 element for submitting on only a single test dataset.

• A single element of this list is an associative array, or dictionary, or hashmap. It should have two keys: dataset and regions. These keys and corresponding values are required.

• The value for the dataset key is just another string: the name of the test dataset (e.g. 00.00.test, or 04.00.test, and so on). The value for regions, however, is yet another list.

• Each element of the list is an associative array / dictionary / hashmap. These maps have 1 required key: coordinates.

• The value for coordinates is a list of (x, y) integer pairs. These pairs identify the (x, y) coordinates of each pixel in the dataset that corresponds to a single cohesive region.

• Multiple distinct regions in the same dataset, therefore, are denoted through multiple dictionaries in the regions list, each with the coordinates key and corresponding list of integer pairs.

## Analysis of Output

1. Recall: Number of matched regions divided by the number of ground-truth regions (i.e., ratio of your correct predictions to the number of actual neurons)
2. Precision: Number of matched regions divided by the number of your regions (i.e., ratio of your correct predictions to the total number of neurons you predicted)
3. Combined: `2 ∗ (recall ∗ precision)/(recall + precision)`
4. Inclusion: Number of intersecting pixels divided by the number of total pixels in the ground-truth regions.
5. Exclusion: Number of intersecting pixels divided by the number of total pixels in your regions

Ref:// 
Project 3 Documentation

[Neurofider Website](http://neurofinder.codeneuro.org/)