Python `dict`：字典的每个键值(key=>value)对用冒号(:)分割，每个对之间用逗号(,)分割，整个字典包括在花括号 **{ }** 中。键值key必须是**唯一**的，但value则不必。如下

      d = { key1 : valye1 , key2 : value2 ,key3 : value1 }

> Q : 创建字典时，如果一个key值出现两次，则后一个值被记录

      dic={'a':1,'a':3}
      print dic
      {'a':3}