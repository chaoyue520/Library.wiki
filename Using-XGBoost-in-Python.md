This document gives a basic walkthrough of xgboost python package. 
***

## 1. Relying Packages

      import pandas as pd
      import numpy as np
      import xgboost as xgb

***

## 2. Data Interface

      na_values=['','NULL','NA','null','na','Na','-9999','-1','Infinity','NaN']

      data_set = pd.read_table('/home/fsg/jiwenchao/data_set_0705.txt'
                               ,sep = '\t'
                               ,na_values = na_values)

### 2.1 split train valid oot dataset 

      train_set = data_set[(data_set.data_set_tag == 1)]
      valid_set = data_set[(data_set.data_set_tag == 2)]
      oot_set = data_set[(data_set.data_set_tag == 3)]

### 2.2 selected model vars 
      col_x_old = list(data_set.columns)
      remove_vars=['passid','sessionid','data_set_tag','risk_tag_union']
      col_x = [x for x in col_x_old if x not in remove_vars]

### 2.3 to DMatrix：train data
      train_data = train_set[col_x].as_matrix()
      train_label = train_set['risk_tag_union'].as_matrix()
      dtrain = xgb.DMatrix(train_data, label = train_label)

### 2.4 to DMatrix：test data
      valid_data = valid_set[col_x].as_matrix()
      valid_label = valid_set['risk_tag_union'].as_matrix()
      dvalid = xgb.DMatrix(valid_data, label = valid_label)

### 2.5 to DMatrix：oot data
      oot_data = oot_set[col_x].as_matrix()
      oot_label = oot_set['risk_tag_union'].as_matrix()
      doot = xgb.DMatrix(oot_data, label = oot_label)

