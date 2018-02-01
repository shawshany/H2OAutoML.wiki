# 引言
做机器学习的老铁们在平时训练模型时，对交叉验证、模型集成想必是绞尽了脑汁。现在我将给各位介绍一个神器。叫做[H2O](http://h2o-release.s3.amazonaws.com/h2o/master/3888/docs-website/h2o-docs/welcome.html)。在读了这篇文章后，你将会：
>* 了解H2O是什么，在哪些地方大放异彩
>* H2O的安装与初步使用
>* 迫不及待地去安装使用（哈哈哈）

# H2O概述

H2O是一个开源的、内存、分布式、快速和可扩展的机器学习和预测分析平台，允许诸位在大数据上构建机器学习模型，并在企业环境中轻松实现这些模型的搭建。

H2O的核心代码是用Java编写的。在H2O中，使用分布式的Key/Value存储来访问和引用所有节点和机器上的数据、模型、对象等。这些算法是在H2O的分布式Map / Reduce框架之上实现的，并且利用Java Fork / Join框架来实现多线程。数据是并行读取的，并分布在整个集群中，并以压缩的方式以列状格式存储在内存中。 H2O的数据解析器具有内置的智能功能，可以猜测传入数据集的模式，并支持以多种格式从多个源获取数据。

H2O的REST API允许外部程序或脚本通过HTTP上的JSON访问H2O的所有功能。 Rest API使用H2O的Web界面（Flow UI），R binding（H2O-R）和Python binding（H2O-Python）。

深度学习，Tree Ensembles和GLRM等各种有监督和无监督算法的速度，质量，易用性和模型部署方便使得H2O成为大数据数据科学非常受欢迎的API。

# H2O的安装及AutoML的使用

## H2O的安装（python）
H2O对 Scala, R, and Python并没有硬性要求，但是Java是必须要会的。接下来我们就讲下在python环境中安装H2O。
首先安装依赖文件:
```
$ pip install requests
$ pip install tabulate
$ pip install scikit-learn
```
接下来下载安装H2O
```
$ pip install -f http://h2o-release.s3.amazonaws.com/h2o/latest_stable_Py.html h2o
```
软件大小100多M。
## AutoML的使用

输入以下代码

```python
import h2o
from h2o.automl import H2OAutoML

h2o.init()
# Import a sample binary outcome train/test set into H2O
train = h2o.import_file("https://s3.amazonaws.com/erin-data/higgs/higgs_train_10k.csv")
test = h2o.import_file("https://s3.amazonaws.com/erin-data/higgs/higgs_test_5k.csv")

# Identify predictors and response
x = train.columns
y = "response"
x.remove(y)

# For binary classification, response should be a factor
train[y] = train[y].asfactor()
test[y] = test[y].asfactor()

# Run AutoML for 30 seconds
aml = H2OAutoML(max_runtime_secs = 30)
aml.train(x = x, y = y,
          training_frame = train,
          leaderboard_frame = test)

# View the AutoML Leaderboard
lb = aml.leaderboard
lb
```

    Checking whether there is an H2O instance running at http://localhost:54321..... not found.
    Attempting to start a local H2O server...
      Java Version: openjdk version "1.8.0_131"; OpenJDK Runtime Environment (build 1.8.0_131-8u131-b11-0ubuntu1.16.10.2-b11); OpenJDK 64-Bit Server VM (build 25.131-b11, mixed mode)
      Starting server from /home/ora/anaconda3/lib/python3.6/site-packages/h2o/backend/bin/h2o.jar
      Ice root: /tmp/tmphnkk6mvy
      JVM stdout: /tmp/tmphnkk6mvy/h2o_ora_started_from_python.out
      JVM stderr: /tmp/tmphnkk6mvy/h2o_ora_started_from_python.err
      Server is running at http://127.0.0.1:54321
    Connecting to H2O server at http://127.0.0.1:54321... successful.



<div style="overflow:auto"><table style="width:50%"><tr><td>H2O cluster uptime:</td>
<td>02 secs</td></tr>
<tr><td>H2O cluster version:</td>
<td>3.16.0.4</td></tr>
<tr><td>H2O cluster version age:</td>
<td>16 days </td></tr>
<tr><td>H2O cluster name:</td>
<td>H2O_from_python_ora_l1c8zv</td></tr>
<tr><td>H2O cluster total nodes:</td>
<td>1</td></tr>
<tr><td>H2O cluster free memory:</td>
<td>6.976 Gb</td></tr>
<tr><td>H2O cluster total cores:</td>
<td>4</td></tr>
<tr><td>H2O cluster allowed cores:</td>
<td>4</td></tr>
<tr><td>H2O cluster status:</td>
<td>accepting new members, healthy</td></tr>
<tr><td>H2O connection url:</td>
<td>http://127.0.0.1:54321</td></tr>
<tr><td>H2O connection proxy:</td>
<td>None</td></tr>
<tr><td>H2O internal security:</td>
<td>False</td></tr>
<tr><td>H2O API Extensions:</td>
<td>XGBoost, Algos, AutoML, Core V3, Core V4</td></tr>
<tr><td>Python version:</td>
<td>3.6.0 final</td></tr></table></div>


    Parse progress: |█████████████████████████████████████████████████████████| 100%
    Parse progress: |█████████████████████████████████████████████████████████| 100%
    AutoML progress: |████████████████████████████████████████████████████████| 100%
    Parse progress: |█████████████████████████████████████████████████████████| 100%



<table>
<thead>
<tr><th>model_id                                             </th><th style="text-align: right;">     auc</th><th style="text-align: right;">  logloss</th></tr>
</thead>
<tbody>
<tr><td>StackedEnsemble_AllModels_0_AutoML_20180201_101807   </td><td style="text-align: right;">0.787269</td><td style="text-align: right;"> 0.554504</td></tr>
<tr><td>StackedEnsemble_BestOfFamily_0_AutoML_20180201_101807</td><td style="text-align: right;">0.783812</td><td style="text-align: right;"> 0.557977</td></tr>
<tr><td>GBM_grid_0_AutoML_20180201_101807_model_0            </td><td style="text-align: right;">0.779296</td><td style="text-align: right;"> 0.562086</td></tr>
<tr><td>GBM_grid_0_AutoML_20180201_101807_model_2            </td><td style="text-align: right;">0.779109</td><td style="text-align: right;"> 0.560944</td></tr>
<tr><td>GBM_grid_0_AutoML_20180201_101807_model_1            </td><td style="text-align: right;">0.775373</td><td style="text-align: right;"> 0.564924</td></tr>
<tr><td>GBM_grid_0_AutoML_20180201_101807_model_3            </td><td style="text-align: right;">0.773419</td><td style="text-align: right;"> 0.567071</td></tr>
<tr><td>GBM_grid_0_AutoML_20180201_101807_model_4            </td><td style="text-align: right;">0.755339</td><td style="text-align: right;"> 0.630771</td></tr>
<tr><td>DRF_0_AutoML_20180201_101807                         </td><td style="text-align: right;">0.740823</td><td style="text-align: right;"> 0.605117</td></tr>
<tr><td>XRT_0_AutoML_20180201_101807                         </td><td style="text-align: right;">0.735793</td><td style="text-align: right;"> 0.604911</td></tr>
<tr><td>GLM_grid_0_AutoML_20180201_101807_model_0            </td><td style="text-align: right;">0.686224</td><td style="text-align: right;"> 0.634806</td></tr>
</tbody>
</table>





    




```python
# The leader model is stored here
aml.leader
```

    Model Details
    =============
    H2OStackedEnsembleEstimator :  Stacked Ensemble
    Model Key:  StackedEnsemble_AllModels_0_AutoML_20180201_101807
    No model summary for this model
    
    
    ModelMetricsBinomialGLM: stackedensemble
    ** Reported on train data. **
    
    MSE: 0.10619313022292985
    RMSE: 0.32587287432821077
    LogLoss: 0.36728814169184465
    Null degrees of freedom: 7993
    Residual degrees of freedom: 7986
    Null deviance: 11050.743244827558
    Residual deviance: 5872.202809369212
    AIC: 5888.202809369212
    AUC: 0.9569241768110353
    Gini: 0.9138483536220705
    Confusion Matrix (Act/Pred) for max f1 @ threshold = 0.4510434688048974: 



<div style="overflow:auto"><table style="width:50%"><tr><td><b></b></td>
<td><b>0</b></td>
<td><b>1</b></td>
<td><b>Error</b></td>
<td><b>Rate</b></td></tr>
<tr><td>0</td>
<td>3039.0</td>
<td>708.0</td>
<td>0.189</td>
<td> (708.0/3747.0)</td></tr>
<tr><td>1</td>
<td>240.0</td>
<td>4007.0</td>
<td>0.0565</td>
<td> (240.0/4247.0)</td></tr>
<tr><td>Total</td>
<td>3279.0</td>
<td>4715.0</td>
<td>0.1186</td>
<td> (948.0/7994.0)</td></tr></table></div>


    Maximum Metrics: Maximum metrics at their respective thresholds
    



<div style="overflow:auto"><table style="width:50%"><tr><td><b>metric</b></td>
<td><b>threshold</b></td>
<td><b>value</b></td>
<td><b>idx</b></td></tr>
<tr><td>max f1</td>
<td>0.4510435</td>
<td>0.8942200</td>
<td>221.0</td></tr>
<tr><td>max f2</td>
<td>0.3725997</td>
<td>0.9326728</td>
<td>253.0</td></tr>
<tr><td>max f0point5</td>
<td>0.6114940</td>
<td>0.9036081</td>
<td>158.0</td></tr>
<tr><td>max accuracy</td>
<td>0.5056487</td>
<td>0.8855392</td>
<td>200.0</td></tr>
<tr><td>max precision</td>
<td>0.9380498</td>
<td>1.0</td>
<td>0.0</td></tr>
<tr><td>max recall</td>
<td>0.1695174</td>
<td>1.0</td>
<td>349.0</td></tr>
<tr><td>max specificity</td>
<td>0.9380498</td>
<td>1.0</td>
<td>0.0</td></tr>
<tr><td>max absolute_mcc</td>
<td>0.5056487</td>
<td>0.7701297</td>
<td>200.0</td></tr>
<tr><td>max min_per_class_accuracy</td>
<td>0.5333867</td>
<td>0.8849746</td>
<td>190.0</td></tr>
<tr><td>max mean_per_class_accuracy</td>
<td>0.5333867</td>
<td>0.8852705</td>
<td>190.0</td></tr></table></div>


    Gains/Lift Table: Avg response rate: 53.13 %
    



<div style="overflow:auto"><table style="width:50%"><tr><td><b></b></td>
<td><b>group</b></td>
<td><b>cumulative_data_fraction</b></td>
<td><b>lower_threshold</b></td>
<td><b>lift</b></td>
<td><b>cumulative_lift</b></td>
<td><b>response_rate</b></td>
<td><b>cumulative_response_rate</b></td>
<td><b>capture_rate</b></td>
<td><b>cumulative_capture_rate</b></td>
<td><b>gain</b></td>
<td><b>cumulative_gain</b></td></tr>
<tr><td></td>
<td>1</td>
<td>0.0100075</td>
<td>0.9118284</td>
<td>1.8822698</td>
<td>1.8822698</td>
<td>1.0</td>
<td>1.0</td>
<td>0.0188368</td>
<td>0.0188368</td>
<td>88.2269838</td>
<td>88.2269838</td></tr>
<tr><td></td>
<td>2</td>
<td>0.0200150</td>
<td>0.9032538</td>
<td>1.8822698</td>
<td>1.8822698</td>
<td>1.0</td>
<td>1.0</td>
<td>0.0188368</td>
<td>0.0376737</td>
<td>88.2269838</td>
<td>88.2269838</td></tr>
<tr><td></td>
<td>3</td>
<td>0.0300225</td>
<td>0.8976278</td>
<td>1.8822698</td>
<td>1.8822698</td>
<td>1.0</td>
<td>1.0</td>
<td>0.0188368</td>
<td>0.0565105</td>
<td>88.2269838</td>
<td>88.2269838</td></tr>
<tr><td></td>
<td>4</td>
<td>0.0400300</td>
<td>0.8922493</td>
<td>1.8822698</td>
<td>1.8822698</td>
<td>1.0</td>
<td>1.0</td>
<td>0.0188368</td>
<td>0.0753473</td>
<td>88.2269838</td>
<td>88.2269838</td></tr>
<tr><td></td>
<td>5</td>
<td>0.0500375</td>
<td>0.8878612</td>
<td>1.8822698</td>
<td>1.8822698</td>
<td>1.0</td>
<td>1.0</td>
<td>0.0188368</td>
<td>0.0941841</td>
<td>88.2269838</td>
<td>88.2269838</td></tr>
<tr><td></td>
<td>6</td>
<td>0.1000751</td>
<td>0.8646618</td>
<td>1.8822698</td>
<td>1.8822698</td>
<td>1.0</td>
<td>1.0</td>
<td>0.0941841</td>
<td>0.1883683</td>
<td>88.2269838</td>
<td>88.2269838</td></tr>
<tr><td></td>
<td>7</td>
<td>0.1499875</td>
<td>0.8402188</td>
<td>1.8775524</td>
<td>1.8807000</td>
<td>0.9974937</td>
<td>0.9991660</td>
<td>0.0937132</td>
<td>0.2820815</td>
<td>87.7552369</td>
<td>88.0699971</td></tr>
<tr><td></td>
<td>8</td>
<td>0.2000250</td>
<td>0.8133639</td>
<td>1.8446244</td>
<td>1.8716754</td>
<td>0.98</td>
<td>0.9943715</td>
<td>0.0923004</td>
<td>0.3743819</td>
<td>84.4624441</td>
<td>87.1675448</td></tr>
<tr><td></td>
<td>9</td>
<td>0.2999750</td>
<td>0.7490769</td>
<td>1.7951059</td>
<td>1.8461629</td>
<td>0.9536921</td>
<td>0.9808173</td>
<td>0.1794208</td>
<td>0.5538027</td>
<td>79.5105903</td>
<td>84.6162910</td></tr>
<tr><td></td>
<td>10</td>
<td>0.4000500</td>
<td>0.6641860</td>
<td>1.6281634</td>
<td>1.7916290</td>
<td>0.865</td>
<td>0.9518449</td>
<td>0.1629385</td>
<td>0.7167412</td>
<td>62.8163409</td>
<td>79.1628951</td></tr>
<tr><td></td>
<td>11</td>
<td>0.5</td>
<td>0.5605949</td>
<td>1.4158250</td>
<td>1.7165058</td>
<td>0.7521902</td>
<td>0.9119340</td>
<td>0.1415117</td>
<td>0.8582529</td>
<td>41.5824997</td>
<td>71.6505769</td></tr>
<tr><td></td>
<td>12</td>
<td>0.5999500</td>
<td>0.4321141</td>
<td>0.9258223</td>
<td>1.5847802</td>
<td>0.4918648</td>
<td>0.8419516</td>
<td>0.0925359</td>
<td>0.9507888</td>
<td>-7.4177664</td>
<td>58.4780151</td></tr>
<tr><td></td>
<td>13</td>
<td>0.7000250</td>
<td>0.3225593</td>
<td>0.3788068</td>
<td>1.4123751</td>
<td>0.20125</td>
<td>0.7503574</td>
<td>0.0379091</td>
<td>0.9886979</td>
<td>-62.1193195</td>
<td>41.2375098</td></tr>
<tr><td></td>
<td>14</td>
<td>0.7999750</td>
<td>0.2409276</td>
<td>0.0989428</td>
<td>1.2482731</td>
<td>0.0525657</td>
<td>0.6631744</td>
<td>0.0098893</td>
<td>0.9985872</td>
<td>-90.1057155</td>
<td>24.8273085</td></tr>
<tr><td></td>
<td>15</td>
<td>0.8999249</td>
<td>0.1645587</td>
<td>0.0141347</td>
<td>1.1112038</td>
<td>0.0075094</td>
<td>0.5903531</td>
<td>0.0014128</td>
<td>1.0</td>
<td>-98.5865308</td>
<td>11.1203781</td></tr>
<tr><td></td>
<td>16</td>
<td>1.0</td>
<td>0.0558224</td>
<td>0.0</td>
<td>1.0</td>
<td>0.0</td>
<td>0.5312735</td>
<td>0.0</td>
<td>1.0</td>
<td>-100.0</td>
<td>0.0</td></tr></table></div>


    
    
    ModelMetricsBinomialGLM: stackedensemble
    ** Reported on validation data. **
    
    MSE: 0.18783313364822057
    RMSE: 0.4333972007849388
    LogLoss: 0.555646918852381
    Null degrees of freedom: 2005
    Residual degrees of freedom: 1998
    Null deviance: 2777.4964239309966
    Residual deviance: 2229.2554384357527
    AIC: 2245.2554384357527
    AUC: 0.7876166353248658
    Gini: 0.5752332706497316
    Confusion Matrix (Act/Pred) for max f1 @ threshold = 0.3557814003482815: 



<div style="overflow:auto"><table style="width:50%"><tr><td><b></b></td>
<td><b>0</b></td>
<td><b>1</b></td>
<td><b>Error</b></td>
<td><b>Rate</b></td></tr>
<tr><td>0</td>
<td>463.0</td>
<td>495.0</td>
<td>0.5167</td>
<td> (495.0/958.0)</td></tr>
<tr><td>1</td>
<td>128.0</td>
<td>920.0</td>
<td>0.1221</td>
<td> (128.0/1048.0)</td></tr>
<tr><td>Total</td>
<td>591.0</td>
<td>1415.0</td>
<td>0.3106</td>
<td> (623.0/2006.0)</td></tr></table></div>


    Maximum Metrics: Maximum metrics at their respective thresholds
    



<div style="overflow:auto"><table style="width:50%"><tr><td><b>metric</b></td>
<td><b>threshold</b></td>
<td><b>value</b></td>
<td><b>idx</b></td></tr>
<tr><td>max f1</td>
<td>0.3557814</td>
<td>0.7470564</td>
<td>271.0</td></tr>
<tr><td>max f2</td>
<td>0.1919339</td>
<td>0.8565737</td>
<td>352.0</td></tr>
<tr><td>max f0point5</td>
<td>0.6149732</td>
<td>0.7418069</td>
<td>157.0</td></tr>
<tr><td>max accuracy</td>
<td>0.5108126</td>
<td>0.7228315</td>
<td>198.0</td></tr>
<tr><td>max precision</td>
<td>0.9245128</td>
<td>1.0</td>
<td>0.0</td></tr>
<tr><td>max recall</td>
<td>0.1152450</td>
<td>1.0</td>
<td>383.0</td></tr>
<tr><td>max specificity</td>
<td>0.9245128</td>
<td>1.0</td>
<td>0.0</td></tr>
<tr><td>max absolute_mcc</td>
<td>0.5108126</td>
<td>0.4439970</td>
<td>198.0</td></tr>
<tr><td>max min_per_class_accuracy</td>
<td>0.5377255</td>
<td>0.7156489</td>
<td>187.0</td></tr>
<tr><td>max mean_per_class_accuracy</td>
<td>0.5108126</td>
<td>0.7216001</td>
<td>198.0</td></tr></table></div>


    Gains/Lift Table: Avg response rate: 52.24 %
    



<div style="overflow:auto"><table style="width:50%"><tr><td><b></b></td>
<td><b>group</b></td>
<td><b>cumulative_data_fraction</b></td>
<td><b>lower_threshold</b></td>
<td><b>lift</b></td>
<td><b>cumulative_lift</b></td>
<td><b>response_rate</b></td>
<td><b>cumulative_response_rate</b></td>
<td><b>capture_rate</b></td>
<td><b>cumulative_capture_rate</b></td>
<td><b>gain</b></td>
<td><b>cumulative_gain</b></td></tr>
<tr><td></td>
<td>1</td>
<td>0.0104686</td>
<td>0.9059318</td>
<td>1.8229735</td>
<td>1.8229735</td>
<td>0.9523810</td>
<td>0.9523810</td>
<td>0.0190840</td>
<td>0.0190840</td>
<td>82.2973464</td>
<td>82.2973464</td></tr>
<tr><td></td>
<td>2</td>
<td>0.0204387</td>
<td>0.8987579</td>
<td>1.7227099</td>
<td>1.7740644</td>
<td>0.9</td>
<td>0.9268293</td>
<td>0.0171756</td>
<td>0.0362595</td>
<td>72.2709924</td>
<td>77.4064420</td></tr>
<tr><td></td>
<td>3</td>
<td>0.0304088</td>
<td>0.8917429</td>
<td>1.8184160</td>
<td>1.7886059</td>
<td>0.95</td>
<td>0.9344262</td>
<td>0.0181298</td>
<td>0.0543893</td>
<td>81.8416031</td>
<td>78.8605932</td></tr>
<tr><td></td>
<td>4</td>
<td>0.0403789</td>
<td>0.8877437</td>
<td>1.6270038</td>
<td>1.7487042</td>
<td>0.85</td>
<td>0.9135802</td>
<td>0.0162214</td>
<td>0.0706107</td>
<td>62.7003817</td>
<td>74.8704175</td></tr>
<tr><td></td>
<td>5</td>
<td>0.0503490</td>
<td>0.8811732</td>
<td>1.8184160</td>
<td>1.7625085</td>
<td>0.95</td>
<td>0.9207921</td>
<td>0.0181298</td>
<td>0.0887405</td>
<td>81.8416031</td>
<td>76.2508503</td></tr>
<tr><td></td>
<td>6</td>
<td>0.1001994</td>
<td>0.8536235</td>
<td>1.7227099</td>
<td>1.7427082</td>
<td>0.9</td>
<td>0.9104478</td>
<td>0.0858779</td>
<td>0.1746183</td>
<td>72.2709924</td>
<td>74.2708215</td></tr>
<tr><td></td>
<td>7</td>
<td>0.1500499</td>
<td>0.8239882</td>
<td>1.5887214</td>
<td>1.6915498</td>
<td>0.83</td>
<td>0.8837209</td>
<td>0.0791985</td>
<td>0.2538168</td>
<td>58.8721374</td>
<td>69.1549796</td></tr>
<tr><td></td>
<td>8</td>
<td>0.2003988</td>
<td>0.7921643</td>
<td>1.5540398</td>
<td>1.6570013</td>
<td>0.8118812</td>
<td>0.8656716</td>
<td>0.0782443</td>
<td>0.3320611</td>
<td>55.4039755</td>
<td>65.7001253</td></tr>
<tr><td></td>
<td>9</td>
<td>0.3000997</td>
<td>0.7256447</td>
<td>1.4068798</td>
<td>1.5739044</td>
<td>0.735</td>
<td>0.8222591</td>
<td>0.1402672</td>
<td>0.4723282</td>
<td>40.6879771</td>
<td>57.3904415</td></tr>
<tr><td></td>
<td>10</td>
<td>0.4002991</td>
<td>0.6465250</td>
<td>1.2760814</td>
<td>1.4993559</td>
<td>0.6666667</td>
<td>0.7833126</td>
<td>0.1278626</td>
<td>0.6001908</td>
<td>27.6081425</td>
<td>49.9355946</td></tr>
<tr><td></td>
<td>11</td>
<td>0.5</td>
<td>0.5432006</td>
<td>1.0814790</td>
<td>1.4160305</td>
<td>0.565</td>
<td>0.7397807</td>
<td>0.1078244</td>
<td>0.7080153</td>
<td>8.1479008</td>
<td>41.6030534</td></tr>
<tr><td></td>
<td>12</td>
<td>0.6001994</td>
<td>0.4459747</td>
<td>0.9046846</td>
<td>1.3306646</td>
<td>0.4726368</td>
<td>0.6951827</td>
<td>0.0906489</td>
<td>0.7986641</td>
<td>-9.5315408</td>
<td>33.0664642</td></tr>
<tr><td></td>
<td>13</td>
<td>0.6999003</td>
<td>0.3588501</td>
<td>0.7273664</td>
<td>1.2447247</td>
<td>0.38</td>
<td>0.6502849</td>
<td>0.0725191</td>
<td>0.8711832</td>
<td>-27.2633588</td>
<td>24.4724723</td></tr>
<tr><td></td>
<td>14</td>
<td>0.8000997</td>
<td>0.2856659</td>
<td>0.6094717</td>
<td>1.1651697</td>
<td>0.3184080</td>
<td>0.6087227</td>
<td>0.0610687</td>
<td>0.9322519</td>
<td>-39.0528275</td>
<td>16.5169675</td></tr>
<tr><td></td>
<td>15</td>
<td>0.8998006</td>
<td>0.2029565</td>
<td>0.4593893</td>
<td>1.0869669</td>
<td>0.24</td>
<td>0.5678670</td>
<td>0.0458015</td>
<td>0.9780534</td>
<td>-54.0610687</td>
<td>8.6966865</td></tr>
<tr><td></td>
<td>16</td>
<td>1.0</td>
<td>0.0667329</td>
<td>0.2190289</td>
<td>1.0</td>
<td>0.1144279</td>
<td>0.5224327</td>
<td>0.0219466</td>
<td>1.0</td>
<td>-78.0971099</td>
<td>0.0</td></tr></table></div>


    
    
    ModelMetricsBinomialGLM: stackedensemble
    ** Reported on cross-validation data. **
    
    MSE: 0.19021917932290436
    RMSE: 0.4361412378151192
    LogLoss: 0.5597680244722494
    Null degrees of freedom: 7993
    Residual degrees of freedom: 7986
    Null deviance: 11053.314251577507
    Residual deviance: 8949.571175262323
    AIC: 8965.571175262323
    AUC: 0.7816115854774708
    Gini: 0.5632231709549416
    Confusion Matrix (Act/Pred) for max f1 @ threshold = 0.39478250550345867: 



<div style="overflow:auto"><table style="width:50%"><tr><td><b></b></td>
<td><b>0</b></td>
<td><b>1</b></td>
<td><b>Error</b></td>
<td><b>Rate</b></td></tr>
<tr><td>0</td>
<td>2001.0</td>
<td>1746.0</td>
<td>0.466</td>
<td> (1746.0/3747.0)</td></tr>
<tr><td>1</td>
<td>689.0</td>
<td>3558.0</td>
<td>0.1622</td>
<td> (689.0/4247.0)</td></tr>
<tr><td>Total</td>
<td>2690.0</td>
<td>5304.0</td>
<td>0.3046</td>
<td> (2435.0/7994.0)</td></tr></table></div>


    Maximum Metrics: Maximum metrics at their respective thresholds
    



<div style="overflow:auto"><table style="width:50%"><tr><td><b>metric</b></td>
<td><b>threshold</b></td>
<td><b>value</b></td>
<td><b>idx</b></td></tr>
<tr><td>max f1</td>
<td>0.3947825</td>
<td>0.7450529</td>
<td>256.0</td></tr>
<tr><td>max f2</td>
<td>0.1915353</td>
<td>0.8603172</td>
<td>349.0</td></tr>
<tr><td>max f0point5</td>
<td>0.5904633</td>
<td>0.7343911</td>
<td>164.0</td></tr>
<tr><td>max accuracy</td>
<td>0.5084678</td>
<td>0.7069052</td>
<td>201.0</td></tr>
<tr><td>max precision</td>
<td>0.9356320</td>
<td>1.0</td>
<td>0.0</td></tr>
<tr><td>max recall</td>
<td>0.0908959</td>
<td>1.0</td>
<td>389.0</td></tr>
<tr><td>max specificity</td>
<td>0.9356320</td>
<td>1.0</td>
<td>0.0</td></tr>
<tr><td>max absolute_mcc</td>
<td>0.5756414</td>
<td>0.4173777</td>
<td>171.0</td></tr>
<tr><td>max min_per_class_accuracy</td>
<td>0.5307710</td>
<td>0.7045637</td>
<td>190.0</td></tr>
<tr><td>max mean_per_class_accuracy</td>
<td>0.5756414</td>
<td>0.7085280</td>
<td>171.0</td></tr></table></div>


    Gains/Lift Table: Avg response rate: 53.13 %
    



<div style="overflow:auto"><table style="width:50%"><tr><td><b></b></td>
<td><b>group</b></td>
<td><b>cumulative_data_fraction</b></td>
<td><b>lower_threshold</b></td>
<td><b>lift</b></td>
<td><b>cumulative_lift</b></td>
<td><b>response_rate</b></td>
<td><b>cumulative_response_rate</b></td>
<td><b>capture_rate</b></td>
<td><b>cumulative_capture_rate</b></td>
<td><b>gain</b></td>
<td><b>cumulative_gain</b></td></tr>
<tr><td></td>
<td>1</td>
<td>0.0100075</td>
<td>0.9088610</td>
<td>1.8352131</td>
<td>1.8352131</td>
<td>0.975</td>
<td>0.975</td>
<td>0.0183659</td>
<td>0.0183659</td>
<td>83.5213092</td>
<td>83.5213092</td></tr>
<tr><td></td>
<td>2</td>
<td>0.0200150</td>
<td>0.9004900</td>
<td>1.7410996</td>
<td>1.7881563</td>
<td>0.925</td>
<td>0.95</td>
<td>0.0174241</td>
<td>0.0357900</td>
<td>74.1099600</td>
<td>78.8156346</td></tr>
<tr><td></td>
<td>3</td>
<td>0.0300225</td>
<td>0.8947453</td>
<td>1.8587415</td>
<td>1.8116847</td>
<td>0.9875</td>
<td>0.9625</td>
<td>0.0186014</td>
<td>0.0543913</td>
<td>85.8741465</td>
<td>81.1684719</td></tr>
<tr><td></td>
<td>4</td>
<td>0.0400300</td>
<td>0.8870404</td>
<td>1.7175712</td>
<td>1.7881563</td>
<td>0.9125</td>
<td>0.95</td>
<td>0.0171886</td>
<td>0.0715799</td>
<td>71.7571227</td>
<td>78.8156346</td></tr>
<tr><td></td>
<td>5</td>
<td>0.0500375</td>
<td>0.8800252</td>
<td>1.7881563</td>
<td>1.7881563</td>
<td>0.95</td>
<td>0.95</td>
<td>0.0178950</td>
<td>0.0894749</td>
<td>78.8156346</td>
<td>78.8156346</td></tr>
<tr><td></td>
<td>6</td>
<td>0.1000751</td>
<td>0.8521482</td>
<td>1.6987485</td>
<td>1.7434524</td>
<td>0.9025</td>
<td>0.92625</td>
<td>0.0850012</td>
<td>0.1744761</td>
<td>69.8748528</td>
<td>74.3452437</td></tr>
<tr><td></td>
<td>7</td>
<td>0.1499875</td>
<td>0.8207969</td>
<td>1.6133741</td>
<td>1.7001653</td>
<td>0.8571429</td>
<td>0.9032527</td>
<td>0.0805274</td>
<td>0.2550035</td>
<td>61.3374146</td>
<td>70.0165333</td></tr>
<tr><td></td>
<td>8</td>
<td>0.2000250</td>
<td>0.7892257</td>
<td>1.5293442</td>
<td>1.6574334</td>
<td>0.8125</td>
<td>0.8805503</td>
<td>0.0765246</td>
<td>0.3315281</td>
<td>52.9344243</td>
<td>65.7433353</td></tr>
<tr><td></td>
<td>9</td>
<td>0.2999750</td>
<td>0.7135059</td>
<td>1.3569304</td>
<td>1.5573075</td>
<td>0.7209011</td>
<td>0.8273561</td>
<td>0.1356251</td>
<td>0.4671533</td>
<td>35.6930446</td>
<td>55.7307489</td></tr>
<tr><td></td>
<td>10</td>
<td>0.4000500</td>
<td>0.6280223</td>
<td>1.2046527</td>
<td>1.4690887</td>
<td>0.64</td>
<td>0.7804878</td>
<td>0.1205557</td>
<td>0.5877090</td>
<td>20.4652696</td>
<td>46.9088654</td></tr>
<tr><td></td>
<td>11</td>
<td>0.5</td>
<td>0.5422533</td>
<td>1.0412557</td>
<td>1.3835649</td>
<td>0.5531915</td>
<td>0.7350513</td>
<td>0.1040735</td>
<td>0.6917824</td>
<td>4.1255655</td>
<td>38.3564869</td></tr>
<tr><td></td>
<td>12</td>
<td>0.5999500</td>
<td>0.4489542</td>
<td>0.9281781</td>
<td>1.3076987</td>
<td>0.4931164</td>
<td>0.6947456</td>
<td>0.0927714</td>
<td>0.7845538</td>
<td>-7.1821882</td>
<td>30.7698728</td></tr>
<tr><td></td>
<td>13</td>
<td>0.7000250</td>
<td>0.3627716</td>
<td>0.7740835</td>
<td>1.2314135</td>
<td>0.41125</td>
<td>0.6542173</td>
<td>0.0774664</td>
<td>0.8620202</td>
<td>-22.5916529</td>
<td>23.1413487</td></tr>
<tr><td></td>
<td>14</td>
<td>0.7999750</td>
<td>0.2811813</td>
<td>0.6384169</td>
<td>1.1573237</td>
<td>0.3391740</td>
<td>0.6148554</td>
<td>0.0638097</td>
<td>0.9258300</td>
<td>-36.1583071</td>
<td>15.7323691</td></tr>
<tr><td></td>
<td>15</td>
<td>0.8999249</td>
<td>0.1935312</td>
<td>0.5394741</td>
<td>1.0887024</td>
<td>0.2866083</td>
<td>0.5783987</td>
<td>0.0539204</td>
<td>0.9797504</td>
<td>-46.0525916</td>
<td>8.8702362</td></tr>
<tr><td></td>
<td>16</td>
<td>1.0</td>
<td>0.0550341</td>
<td>0.2023440</td>
<td>1.0</td>
<td>0.1075</td>
<td>0.5312735</td>
<td>0.0202496</td>
<td>1.0</td>
<td>-79.7655992</td>
<td>0.0</td></tr></table></div>


    





    




```python
# If you need to generate predictions on a test set, you can make
# predictions directly on the `"H2OAutoML"` object, or on the leader
# model object directly

preds = aml.predict(test)

# or:
preds = aml.leader.predict(test)
```

    Parse progress: |█████████████████████████████████████████████████████████| 100%
    stackedensemble prediction progress: |████████████████████████████████████| 100%
    stackedensemble prediction progress: |████████████████████████████████████| 100%

 大家可以发现，本质输入下面两行代码
```python
aml = H2OAutoML(max_runtime_secs = 30)
aml.train(x = x, y = y,
          training_frame = train,
          leaderboard_frame = test)
```

**就能训练好我们的模型，上面两行代码不仅指定了模型运行的时间：30s，而且默认进行交叉验证以及训练了7个GBM1个DRF模型，及两个集成模型。关键是只要两行代码！！！ **

# 总结
我给大家介绍的这个工具是不是很神奇?感兴趣的读者们，可以自行做进一步研究哈。
github：[H2OAutoML](https://github.com/shawshany/H2OAutoML)


