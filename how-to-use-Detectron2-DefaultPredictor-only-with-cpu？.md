```
>>> predictor=DefaultPredictor(cfg)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/detectron2/engine/defaults.py", line 188, in __init__
    self.model = build_model(self.cfg)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/detectron2/modeling/meta_arch/build.py", line 22, in build_model
    model.to(torch.device(cfg.MODEL.DEVICE))
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 612, in to
    return self._apply(convert)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 359, in _apply
    module._apply(fn)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 359, in _apply
    module._apply(fn)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 381, in _apply
    param_applied = fn(param)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 610, in convert
    return t.to(device, dtype if t.is_floating_point() else None, non_blocking)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/cuda/__init__.py", line 166, in _lazy_init
    raise AssertionError("Torch not compiled with CUDA enabled")
AssertionError: Torch not compiled with CUDA enabled
>>> predictor=DefaultPredictor(cfg)
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/detectron2/engine/defaults.py", line 188, in __init__
    self.model = build_model(self.cfg)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/detectron2/modeling/meta_arch/build.py", line 22, in build_model
    model.to(torch.device(cfg.MODEL.DEVICE))
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 612, in to
    return self._apply(convert)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 359, in _apply
    module._apply(fn)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 359, in _apply
    module._apply(fn)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 381, in _apply
    param_applied = fn(param)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/nn/modules/module.py", line 610, in convert
    return t.to(device, dtype if t.is_floating_point() else None, non_blocking)
  File "/home/panda/anaconda3/envs/publaynet/lib/python3.7/site-packages/torch/cuda/__init__.py", line 166, in _lazy_init
    raise AssertionError("Torch not compiled with CUDA enabled")
AssertionError: Torch not compiled with CUDA enabled
```
You can set cfg.MODEL.DEVICE='cpu'. 
Also mentioned in https://github.com/facebookresearch/detectron2/blob/master/GETTING_STARTED.md#inference-with-pre-trained-models


copy from https://github.com/facebookresearch/detectron2/issues/374
