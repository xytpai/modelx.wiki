## Wiki

```txt
执行下面任务

ROOT_DIR=/home/yuxu/datax-open
${ROOT_DIR} 是高质量 LLM Pretrain 世界数据集。
我现在下载了wiki词条，中文英文都有，可能有重复词条，去重，取质量高的。
你得先把他们成功解码出UTF-8格式（如果是中文你要确保解码出的是真简体汉字，且是通顺的语句）。
如果有英文单词，最好不要在单词中间加空格，保留流畅书写方式。
中文要是简体中文。结构化表述需要 Markdown 格式。

然后你得按类似：
{
  "id":"wiki_zh_202607_2830734",
  "language":"zh",
  "meta":{"title":"硬式摇滚", "original_title":"硬式搖滾","source_file":"wikipedia_zh_all_nopic_2026-07.zim"},
  "text":"# 硬式摇滚\n\n| 硬式摇滚 |  |\n| --- | --- |\n| 风格起源 | 蓝调摇滚; 车库摇滚; 迷幻摇滚; 摇滚 |\n| 文化起源 | 1960年代中期的英国与美国 |\n| 典型乐器 | 电吉他 - 贝斯 - 主唱 - 鼓 - 偶时钢琴等键盘 |\n| 类型分支 |  |\n| 另类摇滚 – 华丽金属 – 油渍摇滚 – 重金属 – 庞克摇滚 |  |\n| 其他主题 |  |\n| 基调强节奏 - 歌剧摇滚 - 摇滚乐团 - 演奏者 - 摇滚名人堂 - 社会影响 |  |\n\n**硬式摇滚**（英语：hard rock）也称为**硬摇滚**，或称为**重摇滚**（英语：heavy rock），是一种摇滚乐流派，发源于1960年代的蓝调摇滚、车库摇滚与迷幻摇滚，比以往的摇滚乐更为猛烈。硬式摇滚主要使用大量回馈效果的音箱，加上产生失真的吉他效果器，其中电吉他加上娃娃音和其他音效的效果器，电贝斯也是可以，鼓组及键盘乐器（钢琴、电子琴、魔音琴）等乐器。\n\n## 演变\n\n**硬式摇滚**在1970年代发展成为主流音乐的流行音乐流派，其中包括谁人乐团，齐柏林飞船乐队，黑色安息日乐队，深紫色乐团，荒原狼乐团，史密斯飞船乐队，AC/DC和范·海伦等乐团。1980年代，其中一些硬摇滚乐团从硬式摇滚转变成流行摇滚乐团，其他的乐团仍然维持硬式摇滚。1980年中期，达到商业成功的高峰，像邦乔飞乐团，威豹乐队这类的魅力金属乐团，和早期的枪与玫瑰乐团，都在后来取得商业上的巨大成功。1990年代，硬式摇滚开始受到R&B，嘻哈音乐，城市流行乐，油渍摇滚，和英伦摇滚等音乐的流行和商业成功所冲淡。\n\n尽管如此发展，许多后油渍摇滚依然采用硬式摇滚的音乐元素形式， 新创立的乐团尝试复兴车库摇滚和后庞克文化音乐形式的新硬式摇滚乐团。像车库摇滚的白线条乐团，鼓击乐团，音特波乐团，及后来的黑键乐团。1970年代末演变出子类别重金属音乐，而第一批自称重金属的乐团包含了犹大祭司舍弃蓝调和摇滚的原来方向，而往重金属乐发展。\n\n## 参考资料\n\n- 维基共享资源上的相关多媒体资源：硬式摇滚"
}
的格式把训练切片给放进去，一行一个，也就是jsonl文件。
切片最好要覆盖全，不要重，要高质量，目前训练窗口是 8192 token，你要裁到窗口以内，所以每个切片不要超了，要高质量。
可能会有OCR问题比如错词/重复/无用信息啥的，概率应该不高，如果有明确错误就改下。
格式化文本请用markdown表示，图像以及垃圾信息删掉。
怎么裁切你也得自己琢磨下，反正要高质量数据。有效数据尽可能忠于原文。

全部放到 ${ROOT_DIR}/wiki 下，然后一个文件差不多 200MB （多一点少一点都行）

由于token消耗量可能比较大，简单任务转发到 private server api 抽。 (需要用当前agent工程的openai api类似方式)

```

## Periodicals

```text
执行下面任务

ROOT_DIR=/home/yuxu/datax-open
${ROOT_DIR} 是高质量 LLM Pretrain 世界数据集。
帮我搜集下符合开源许可协议的报刊/期刊/杂志/新闻类的高质量数据，语言范围中文英文。
然后下载下来做成数据集，可能有重复的，去重，取质量高的。
你得先把他们成功解码出UTF-8格式（如果是中文你要确保解码出的是真汉字，且是通顺的语句）。
如果有英文单词，最好不要在单词中间加空格，保留流畅书写方式。
中文必须要简体中文，如果原文本时繁体请转简体。结构化表述需要 Markdown 格式。
如果有公式或者关键数据/代码啥的可以保留latex/code之类的格式，你自己看

然后你得按类似wiki这样的结构：
{
  "id":"wiki_zh_202607_2830734",
  "language":"zh",
  "meta":{"title":"硬式摇滚", "original_title":"硬式搖滾","source_file":"wikipedia_zh_all_nopic_2026-07.zim"},
  "text":"# 硬式摇滚\n\n| 硬式摇滚 |  |\n| --- | --- |\n| 风格起源 | 蓝调摇滚; 车库摇滚; 迷幻摇滚; 摇滚 |\n| 文化起源 | 1960年代中期的英国与美国 |\n| 典型乐器 | 电吉他 - 贝斯 - 主唱 - 鼓 - 偶时钢琴等键盘 |\n| 类型分支 |  |\n| 另类摇滚 – 华丽金属 – 油渍摇滚 – 重金属 – 庞克摇滚 |  |\n| 其他主题 |  |\n| 基调强节奏 - 歌剧摇滚 - 摇滚乐团 - 演奏者 - 摇滚名人堂 - 社会影响 |  |\n\n**硬式摇滚**（英语：hard rock）也称为**硬摇滚**，或称为**重摇滚**（英语：heavy rock），是一种摇滚乐流派，发源于1960年代的蓝调摇滚、车库摇滚与迷幻摇滚，比以往的摇滚乐更为猛烈。硬式摇滚主要使用大量回馈效果的音箱，加上产生失真的吉他效果器，其中电吉他加上娃娃音和其他音效的效果器，电贝斯也是可以，鼓组及键盘乐器（钢琴、电子琴、魔音琴）等乐器。\n\n## 演变\n\n**硬式摇滚**在1970年代发展成为主流音乐的流行音乐流派，其中包括谁人乐团，齐柏林飞船乐队，黑色安息日乐队，深紫色乐团，荒原狼乐团，史密斯飞船乐队，AC/DC和范·海伦等乐团。1980年代，其中一些硬摇滚乐团从硬式摇滚转变成流行摇滚乐团，其他的乐团仍然维持硬式摇滚。1980年中期，达到商业成功的高峰，像邦乔飞乐团，威豹乐队这类的魅力金属乐团，和早期的枪与玫瑰乐团，都在后来取得商业上的巨大成功。1990年代，硬式摇滚开始受到R&B，嘻哈音乐，城市流行乐，油渍摇滚，和英伦摇滚等音乐的流行和商业成功所冲淡。\n\n尽管如此发展，许多后油渍摇滚依然采用硬式摇滚的音乐元素形式， 新创立的乐团尝试复兴车库摇滚和后庞克文化音乐形式的新硬式摇滚乐团。像车库摇滚的白线条乐团，鼓击乐团，音特波乐团，及后来的黑键乐团。1970年代末演变出子类别重金属音乐，而第一批自称重金属的乐团包含了犹大祭司舍弃蓝调和摇滚的原来方向，而往重金属乐发展。\n\n## 参考资料\n\n- 维基共享资源上的相关多媒体资源：硬式摇滚"
}

的格式把训练切片给放进去，一行一个，也就是jsonl文件。
切片最好要覆盖全，不要重，要高质量，目前训练窗口是 8192 token，你要裁到窗口以内，所以每个切片不要超了，要高质量。
可能会有OCR问题比如错词/重复/无用信息啥的，概率应该不高，如果有明确错误就改下。
格式化文本请用markdown表示，图像以及垃圾信息删掉。
怎么裁切你也得自己琢磨下，反正要高质量数据。有效数据尽可能忠于原文。

全部放到 ${ROOT_DIR}/periodicals 下，然后一个文件差不多 200MB （多一点少一点都行）
需要更新下总sha256sum表，按字典序。

由于token消耗量可能比较大，简单任务转发到 private server api 抽。 (需要用当前agent工程的openai api类似方式)
```

```
python3 infer.py --model 2B --prompt "你好，请介绍一下自己。"
你好！我是一个人工智能助手，可以帮助你回答问题、提供信息和建议，覆盖各种话题，包括科学、数学、文学、历史以及日常生活等等。请随时询问你想知道的内容！

python3 infer.py --model 2B --prompt "1+2*(11+3)=?"
The correct expression is 1+2*(11+3)=1+2*14=1+28=29.

python3 infer.py --model 2B --prompt "Please solve the x: x^2+2 = 11"
To solve the equation x^2 + 2 = 11, you just need to isolate x on one side of the equation. Here's the step-by-step process:

1. Subtract 2 from both sides of the equation to get x^2 = 9.
2. Divide both sides of the equation by the value of x^2, which is 9, to get x = sqrt(9).

3. Calculate the square root of both sides of the equation to get x = 3 or -3. Since the square root of a negative number is not defined in real numbers, we only consider the positive root.

Therefore, the solution to the equation x^2 + 2 = 11 is x = 3.

python3 infer.py --model 2B --prompt "Write a fairly long story guided by the question of whether consciousness exists. Aim for about 400 words."

The intangible essence of consciousness is beyond the reach of the physical, in the cognitive and psychological sciences at large. The Persona's mind, with its complex blend of thoughts, beliefs, emotions, and experiences, is not necessary to be considered the first person of a person until there is a chance that they can recognize the true one. While it is possible that consciousness can be found in some forms of the brain, it cannot be considered the "minuscule" or least accessible organ of the human mind. 

For, so are we, more informed than ever? We must remain vigilant in believing in our own existence and recognizing our own worth. Would you explain the reason for our belief in a person or something else? There are no considerations for me, but no matter how you remember or know, our own being should still be regarded as the "minuscule" or least accessible organ of the human mind. In fact, in a world devoid of physical sensations, there are no physical states of mind, no sensory data, no brain found.

root@hjbog-srdc-35:/home/yuxu/modelx# python3 infer.py --model 2B --prompt "世界上最可怕的物种是啥？并说明为啥可怕"
Loading /home/yuxu/modelx/checkpoints/datax-2B on cuda...
当了病原体的病原体都被杀死、或者植物无法产生毒素时，入侵物种——包括根茎炎和地衣病，都会危害健康。并说明为什么最可怕的物种是根茎炎，而不是植物本身，而是根茎炎可能导致的病原体入侵物种库姆病（Trissob），根茎炎根茎炎则会导致根茎炎根茎炎。

根茎炎是矮植物病原体抗性的典型，感染后可迅速失去活力，抗药性很强，比病原体的破坏性更强，根茎炎形成大量根茎炎根茎炎等病原体，严重时可造成根茎炎根茎炎。而且，因为一切可能都没有导致根茎炎的严重程度，且可能会在根茎炎根茎炎出现不分枝的现象的情况下发生。根茎炎根茎炎的严重程度和持续时间都与根茎炎根茎炎完全无关，特别的根茎炎根茎炎通常与根茎炎根茎炎完全无关，可导致根茎炎根茎炎，因为各种病原体对根茎炎根茎炎的耐受程度不一，如根茎炎根茎炎的耐受性一般大于根茎炎根茎炎的耐受性。

如果根茎炎根茎炎没有严重程度，那么它可能会遭受更多根茎炎，包括根茎炎根茎炎等，如根茎炎根茎炎不常见，细菌等，因此需要找到根茎炎根茎炎的严重程度，以获取某种极端的药物和机制，例如根茎炎根茎炎。当然，根茎炎根茎炎的严重程度应该多于根茎炎根茎炎的严重程度，所以最好找医生进行根茎炎根茎炎的评估与制定，以获得明确的治疗方案。

root@hjbog-srdc-35:/home/yuxu/modelx# python3 infer.py --model 2B --prompt "What is the most terrifying animal in the world? why? Tell me why?"
Loading /home/yuxu/modelx/checkpoints/datax-2B on cuda...
The most terrifying animal in the world is the pet marvels
```