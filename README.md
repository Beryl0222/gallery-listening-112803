# 展馆听读资料

业务资料由各方以本地交换文件提交。资料中的组织、人名和事件为合成内容。Python 3.11.2 可直接读取，使用标准库。

## 文本交换

`materials/desk.jsonl` 使用 UTF-8，每行是一条记录。`id` 是本套资料中的唯一编号，`kind` 与 `body` 保留提供者的类别与正文，`refs` 是提供者给出的关联编号，未必已经确认含义或归属。`attrs` 是随正文交来的元数据。输入顺序不代表生效或发生顺序。

展品卡 parts 列馆员识别部品的短名。停留点 seconds 是现场可停留的秒数，visible 列当时能直接看到的表面。游线 refs 按走访顺序记录，entry_points 是允许直接开始收听的点位。资料中的语言为中文。字数口径来自听读记录。下发记录是便携导览机的交接留存，布展变更以 effective 计。

## 读档

```sh
python3 records.py materials/desk.jsonl
python3 records.py materials/desk.jsonl --record D02
python3 -m unittest discover -s tests -v
```

读档输出资料分布或指定记录的原内容。检查涵盖资料引用、编码保真及交换文件内的编号冲突。
