Welcome to the makefile_study wiki!

obj=*.o<br>
target=app<br>

$(target):$(obj)<br>
    gcc $(obj) -o $(targert)<br>

%.o:%.c<br>
    gcc -c $< -o $@<br>


$< : 规则中的第一个依赖<br>
$@ : 规则中的目标<br>
$' : 规则中的所有依赖<br>
