# MSDCW Street Block Modified
代码来源自文章：   
Tang, J., Xu, L., Yu, H. et al. A dataset of multi-level street-block divisions of 985 cities worldwide. Sci Data 12, 456 (2025). https://doi.org/10.1038/s41597-025-04704-7

基于行政区边界与道路网数据的街区块提取脚本。项目当前核心脚本为 `MSDCW_Street_Block_Modified.py`，会读取 Shapefile 格式的行政区与道路数据，按道路等级生成 1-5 级街区块，并将结果输出为 ESRI Shapefile。

## 功能特点

- 读取行政区边界与道路网 Shapefile 数据。
- 根据道路 `fclass` 字段映射道路宽度。
- 通过道路缓冲区与行政区差集生成街区块。
- 按 Level1-Level5 逐级提取街区块结果。
- 自动导出行政区裁剪结果、道路裁剪结果与各级街区块 Shapefile。
- 对 `Polygon`、`MultiPolygon` 与 `GeometryCollection` 做基础几何过滤和修复。

## 运行环境

建议使用 Conda 或虚拟环境管理 Python 依赖。

核心依赖：

- Python 3.10+
- GeoPandas
- Shapely

安装依赖：

```powershell
python -m pip install geopandas shapely
```

> GeoPandas 依赖 Fiona、PyProj、GDAL 等地理空间库。如果直接使用 `pip` 安装失败，建议改用 Conda 环境安装 GeoPandas。

## 数据准备

脚本默认读取仓库根目录下的两组 Shapefile：

| 数据类型 | 默认文件名 | 必需字段 | 说明 |
| --- | --- | --- | --- |
| 行政区边界 | `addadmin.shp` | `NAME_0`、`Name` | `NAME_0` 用于国家或地区名，`Name` 用于城市或行政区名 |
| 道路网 | `addroad.shp` | `fclass` | 用于判断道路等级和缓冲宽度 |

Shapefile 需要保留完整配套文件，例如：

```text
addadmin.shp
addadmin.dbf
addadmin.shx
addadmin.prj
addadmin.cpg

addroad.shp
addroad.dbf
addroad.shx
addroad.prj
addroad.cpg
```

当前脚本中输入前缀固定为：

```python
regionname = "add"
```

因此会读取 `addadmin.shp` 与 `addroad.shp`。如果需要更换输入文件名前缀，需要修改脚本中的 `regionname`。

## 快速开始

1. 将行政区和道路网 Shapefile 放在仓库根目录。

2. 确保输出目录存在。

```powershell
mkdir output
```

3. 安装依赖。

```powershell
python -m pip install geopandas shapely
```

4. 运行脚本。

```powershell
python .\MSDCW_Street_Block_Modified.py
```

5. 查看输出结果。

```text
output/
```

## 核心流程

脚本的主要处理流程如下：

1. 读取 `addadmin.shp` 行政区边界。
2. 读取 `addroad.shp` 道路网。
3. 逐个行政区裁剪道路数据。
4. 根据道路 `fclass` 字段计算道路宽度。
5. 对道路生成缓冲区。
6. 用行政区边界扣除道路缓冲区，得到候选街区块。
7. 根据面积阈值过滤过小街区块。
8. 通过正负缓冲进行形态整理。
9. 去除孔洞并合并几何。
10. 导出各级 Shapefile。

## 道路等级规则

脚本会根据道路类型映射道路宽度：

| 道路类型 `fclass` | 道路宽度 |
| --- | ---: |
| `motorway`、`trunk`、`trunk_link`、`motorway_link` | 24 米 |
| `primary`、`primary_link` | 20 米 |
| `secondary`、`secondary_link` | 16 米 |
| `tertiary`、`tertiary_link` | 12 米 |
| `residential`、`unclassified`、`construction` | 8 米 |

街区块分级规则：

| 等级 | 参与道路宽度 | 最小面积阈值 | 形态整理阈值 |
| --- | ---: | ---: | ---: |
| Level1 | 24 米 | 10000 | 42 米 |
| Level2 | 20 米 | 10000 | 35 米 |
| Level3 | 16 米 | 1000 | 28 米 |
| Level4 | 12 米 | 100 | 22 米 |
| Level5 | 8 米 | 100 | 16 米 |

未匹配到上述类型的道路会使用默认宽度 4 米，但当前 Level1-Level5 生成流程不会使用 4 米道路。

## 输出结果

所有结果默认输出到 `output/` 目录，编码为 `GBK`，坐标系设置为 `EPSG:4326`。

每个行政区会生成：

```text
{城市名}admin.shp
{城市名}road.shp
{国家名}_{城市名}_Level1.shp
{国家名}_{城市名}_Level2.shp
{国家名}_{城市名}_Level3.shp
{国家名}_{城市名}_Level4.shp
{国家名}_{城市名}_Level5.shp
```

示例：

```text
output/Guangzhouadmin.shp
output/Guangzhouroad.shp
output/China_Guangzhou_Level1.shp
output/China_Guangzhou_Level2.shp
output/China_Guangzhou_Level3.shp
output/China_Guangzhou_Level4.shp
output/China_Guangzhou_Level5.shp
```

如果处理过程中出现异常，脚本会将错误信息追加写入：

```text
log.txt
```

## 目录结构

```text
.
├── MSDCW_Street_Block_Modified.py
├── addadmin.shp
├── addadmin.dbf
├── addadmin.shx
├── addroad.shp
├── addroad.dbf
├── addroad.shx
├── output/
└── log.txt
```

## 注意事项

- 当前脚本默认使用 `EPSG:4326` 经纬度坐标系。
- 脚本中的米到经纬度换算和面积换算为近似计算，适合快速处理和局部范围分析。
- 如果用于大范围区域或高精度制图，建议先将数据投影到合适的米制坐标系后再处理。
- 输入 Shapefile 的字段名需要与脚本一致，尤其是行政区的 `NAME_0`、`Name` 和道路的 `fclass`。
- Shapefile 文件名、字段名和编码对运行结果有直接影响，批量处理前建议先用小范围数据验证。

## 常见问题

### 运行后没有生成结果怎么办？

先确认 `output/` 目录存在，并检查输入数据是否放在仓库根目录。随后查看 `log.txt` 是否记录了异常信息。

### 能不能直接换成其他城市数据？

可以。将行政区和道路网数据整理为 `addadmin.shp` 与 `addroad.shp`，并保证字段满足脚本要求即可。如果想使用其他文件名前缀，需要修改脚本中的 `regionname`。

### 为什么输出面积和距离可能不精确？

当前脚本在 `EPSG:4326` 经纬度坐标下做近似换算。经纬度不是等距坐标，大范围区域会产生更明显的误差。高精度场景建议先使用投影坐标系。

### 为什么部分道路没有参与街区块分级？

脚本只在 Level1-Level5 中使用 24、20、16、12、8 米道路。未匹配到规则的道路会被赋予默认宽度 4 米，因此不会进入当前五级结果。
