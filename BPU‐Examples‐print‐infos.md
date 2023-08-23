## [print-infos] BIN模型信息打印

该例子源码可参考[examples/BPU/print-infos.cpp](https://github.com/Li-Zhaoxi/OpenWanderary/tree/main/examples/BPU/print-infos.cpp)。



该例子用于打印BIN模型的输入输出Tensor信息，其关联两个参数：
- `binpath`：[必选] BIN模型文件目录。
- `mode`：[可选]信息打印模式，可以通过API或wdr封装的类对模型文件进行打印，可选参数为`class`和`wdrapi`。

使用示例如下所示，输入如下指令，可以得到模型的相关参数信息。
`sudo ./build/examples/BPU/print-infos --binpath projects/torchdnn/data/dcmt/DCMT.bin --mode=class`

```bash
I0824 00:45:52.779925 153750 print-infos.cpp:34] binpath: "projects/torchdnn/data/dcmt/DCMT.bin"
I0824 00:45:52.780546 153750 print-infos.cpp:35] mode: class
[BPU_PLAT]BPU Platform Version(1.3.3)!
[HBRT] set log level as 0. version = 3.15.25.0
[DNN] Runtime version = 1.18.4_(3.15.25 HBRT)
[A][DNN][packed_model.cpp:234][Model](2023-08-24,00:45:53.504.66) [HorizonRT] The model builder version = 1.15.5
I0824 00:45:53.863669 153750 print-infos.cpp:61] model num: 1, model names: DCMT,
I0824 00:45:53.863749 153750 print-infos.cpp:64] [hbDNNTensorProperties] List Properties:
{
  "alignedShape": "[hbDNNTensorShape] dim: 4 [1x255x256x4]",
  "quantiType": 261120,
  "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
  "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
  "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NHWC",
  "tensorType": "[hbDNNDataType]: HB_DNN_IMG_TYPE_BGR",
  "validShape": "[hbDNNTensorShape] dim: 4 [1x255x255x3]"
}
I0824 00:45:53.865082 153750 print-infos.cpp:67] [hbDNNTensorProperties] List Properties:
{
  "alignedShape": "[hbDNNTensorShape] dim: 4 [1x1x31x31]",
  "quantiType": 3844,
  "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
  "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
  "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NCHW",
  "tensorType": "[hbDNNDataType]: HB_DNN_TENSOR_TYPE_F32",
  "validShape": "[hbDNNTensorShape] dim: 4 [1x1x31x31]"
}
I0824 00:45:53.865278 153750 print-infos.cpp:71] DCMT, [Net] All Input && Output Tensor Properties:
{
  "Input": [
    {
      "alignedShape": "[hbDNNTensorShape] dim: 4 [1x255x256x4]",
      "quantiType": 261120,
      "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
      "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
      "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NHWC",
      "tensorType": "[hbDNNDataType]: HB_DNN_IMG_TYPE_BGR",
      "validShape": "[hbDNNTensorShape] dim: 4 [1x255x255x3]"
    },
    {
      "alignedShape": "[hbDNNTensorShape] dim: 4 [1x127x128x4]",
      "quantiType": 65024,
      "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
      "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
      "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NHWC",
      "tensorType": "[hbDNNDataType]: HB_DNN_IMG_TYPE_BGR",
      "validShape": "[hbDNNTensorShape] dim: 4 [1x127x127x3]"
    },
    {
      "alignedShape": "[hbDNNTensorShape] dim: 4 [1x4x1x1]",
      "quantiType": 16,
      "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
      "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
      "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NCHW",
      "tensorType": "[hbDNNDataType]: HB_DNN_TENSOR_TYPE_F32",
      "validShape": "[hbDNNTensorShape] dim: 4 [1x4x1x1]"
    }
  ],
  "Output": [
    {
      "alignedShape": "[hbDNNTensorShape] dim: 4 [1x1x31x31]",
      "quantiType": 3844,
      "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
      "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
      "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NCHW",
      "tensorType": "[hbDNNDataType]: HB_DNN_TENSOR_TYPE_F32",
      "validShape": "[hbDNNTensorShape] dim: 4 [1x1x31x31]"
    },
    {
      "alignedShape": "[hbDNNTensorShape] dim: 4 [1x4x31x31]",
      "quantiType": 15376,
      "scale": "[hbDNNQuantiScale] scaleLen: 0, scaleData: 0 [], zeroPointLen: 0, zeroPointData:  []",
      "shift": "[hbDNNQuantiShift] shiftLen: 0, shiftData: []",
      "tensorLayout": "[hbDNNTensorLayout]: HB_DNN_LAYOUT_NCHW",
      "tensorType": "[hbDNNDataType]: HB_DNN_TENSOR_TYPE_F32",
      "validShape": "[hbDNNTensorShape] dim: 4 [1x4x31x31]"
    }
  ],
  "name": "DCMT"
}
```