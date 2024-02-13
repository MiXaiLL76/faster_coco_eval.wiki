This package contains a faster implementation of the
 [pycocotools](https://github.com/cocodataset/cocoapi/tree/master/PythonAPI/pycocotools) `COCOEval` class.  
To import and use `COCOeval_faster` type:

````python  
from faster_coco_eval import COCO, COCOeval_faster
....
````

```python
iouType = "segm"
useCats = False

cocoGt = COCO(prepared_coco_in_dict_or_path_to_coco_file)
cocoDt = cocoGt.loadRes(prepared_anns_or_path_to_anns_file)

cocoEval = COCOeval_faster(cocoGt, cocoDt, iouType, extra_calc=True)
cocoEval.params.maxDets = [len(cocoGt.anns)]

if not useCats:
    cocoEval.params.useCats = 0

cocoEval.evaluate()
cocoEval.accumulate()
cocoEval.summarize()

print(cocoEval.stats_as_dict)
```

Further use is identical to the official library