 
```python
import sys
def display(prefix, total_size, start, end, width=60, file=sys.stdout):

    nTotal_size=int(total_size, 16)
    nStart=int(start, 16)
    nEnd=int(end, 16)

    pos_s = int(width * nStart / nTotal_size)
    pos_e = int(width * nEnd / nTotal_size)
    file.write("%s[%s%s%s]\n" % (prefix, "."*pos_s, "#"*(pos_e - pos_s), "."*(int(width) - pos_e)))
    file.flush()

display("t3", '0x20000', '0x00000000', '0x00000fa4', 120)
display("t1", '0x20000', '0x00000fa4', '0x00000fa8', 120)
display("t2", '0x20000', '0x00000fa8', '0x0000e694', 120)
```