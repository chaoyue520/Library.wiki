for循环中 `continue` 和 `break` 的区别：

* continue在于跳出本次循环

      >>> for letter in 'Python':
              if letter=='h':
                  continue
              print 'this is ',letter
      结果:
      this is  P
      this is  y
      this is  t
      this is  o
      this is  n

>
* break直接跳出循环

      >>> for letter in 'Python':
              if letter=='h':
                  break
              print 'this is ',letter
      结果:
      this is  P
      this is  y
      this is  t
