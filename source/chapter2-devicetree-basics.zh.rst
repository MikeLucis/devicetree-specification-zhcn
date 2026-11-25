.. SPDX-License-Identifier: Apache-2.0

.. _chapter-devicetree:

Devicetree
==============

概述
--------

|spec| 规定了一种称为 *设备树* 的构造方式，用于描述系统硬件。启动程序会将设备树加载到客户端程序的内存中，并将指向设备树的指针传递给客户端。

本章描述了设备树的逻辑结构，并规定了用于描述设备节点的基础属性集。:numref:`Chapter %s <chapter-device-node-requirements>` 指定了符合 |spec| 标准的设备树所需的某些设备节点。:numref:`Chapter %s <chapter-device-bindings>` 描述了由 |spec| 定义的设备绑定——即表示特定设备类型或类别的要求。:numref:`Chapter %s <chapter-fdt-structure>` 描述了设备树的内存编码方式。

设备树是一种树状数据结构，其节点描述了系统中的设备。每个节点都包含描述所表示设备特性的属性/值对。每个节点恰好有一个父节点，除了根节点没有父节点之外。

在此上下文中，设备可以是实际的硬件设备，例如 UART。它也可以是硬件设备的一部分，例如 TPM 中的随机数生成器。它还可能是通过虚拟化提供的设备，例如提供对连接到远程 CPU 的 I2C 设备访问权限的协议。设备可能包括由运行在更高特权级别或远程处理器上的固件实现的功能。设备树中的节点不要求是物理硬件设备，但通常它们与物理硬件设备有一定的关联。节点的设计不应针对特定操作系统或项目需求，而应描述任何操作系统或项目都可以实现的内容。

设备树通常用于描述那些无法被客户端程序动态检测到的设备。例如，PCI架构允许客户端探测并检测连接的设备，因此可能不需要描述PCI设备的设备树节点。然而，在系统中，设备节点通常用于描述PCI主机桥设备。如果通过探测无法检测到该桥接器，则需要使用此节点，否则则可选。此外，引导加载程序可能会进行PCI探测，并产生包含其扫描结果的设备树，以便传递给操作系统。

**示例**

:numref:`example-simple-devicetree` 展示了一个简单设备树的示例表示，该设备树几乎完整到可以启动一个简单的操作系统，其中描述了平台类型、CPU、内存以及单个UART。设备节点显示了每个节点内的属性和值。

.. _example-simple-devicetree:
.. digraph:: tree
   :caption: 设备树示例

rankdir = LR;
ranksep = equally;
size = "6,8"
node [ shape="Mrecord"; width="3.5"; fontname = Courier; ];

"/" [ label = "\N |
   model="fsl,mpc8572ds" \l
   compatible="fsl,mpc8572ds" \l
   #address-cells=<1>\l
   #size-cells=<1>\l"]

“cpus” [ label=”\N |
   #address-cells=<1>\l
   #size-cells=<0>\l”]

“cpu@0” [ label=”\N |
   device_type=\"cpu\"\l
   reg=<0>\l
   timebase-frequency=<825000000>\l
   clock-frequency=<825000000>\l”

“cpu@1” [ label=”\N |
   device_type=\"cpu\"\l
   reg=<1>\l
   timebase-frequency=<825000000>\l
   clock-frequency=<825000000>\l”

“memory@0” [ label=”\N |
   device_type=\"memory\"\l
   reg=<0 0x20000000>\l”]

“uart@fe001000” [ label=”\N |
   compatible=\"ns16550\"\l
   reg=\<0xfe001000 0x100\>\l”

“chosen” [ label=”\N |
bootargs=\"root=/dev/sda2\"\l”]

“别名”[ label=”\N |
serial0=\"/uart@fe001000\"\l”]

"/":e -> "cpus":w  
"cpus":e -> "cpu@0":w  
"cpus":e -> "cpu@1":w  
"/":e -> "memory@0":w  
"/":e -> "uart@fe001000":w  
"/":e -> "chosen":w  
"/":e -> "aliases":w

设备树结构和约定
------------------------------------

.. _sect-node-names:

节点名称
~~~~~~~~~~

节点名称要求
^^^^^^^^^^^^^^^^^^^^^^

设备树中的每个节点都遵循以下命名惯例：

   ``node-name@unit-address``

*node-name* 组件指定节点的名称。其长度应为 1 到 31 个字符，且完全由 :numref:`node-name-characters` 中的字符集组成。

.. tabularcolumns:: | c p{8cm} |
.. _node-name-characters:
.. table:: Valid characters for node names

======== ================  
字符描述  
======== ================  
``0-9``     数字  
``a-z``    小写字母  
``A-Z``     大写字母  
``,``     逗号  
``.``     句号  
``_``     下划线  
``+``     加号  
``-``     破折号  
======== ================

*节点名称*应以小写或大写字母开头，并应描述设备的一般类别。

名称中的*单元地址*组件特定于节点所在的总线类型。它由:numref:`node-name-characters`字符集中一个或多个ASCII字符组成。单元地址必须与节点*reg*属性中指定的第一个地址相匹配。如果节点没有*reg*属性，则必须省略*@单元地址*，此时仅使用*节点名称*即可在树中的同一层级区分该节点与其他节点。特定总线的绑定可能对*reg*和*单元地址*的格式有额外的、更具体的要求。

对于没有 *@unit-address* 的 *node-name*，该 *node-name* 必须在树中的同一层级上唯一于任何其他属性名称。

根节点没有节点名称或单元地址。它通过斜杠（/）来标识。

.. _example-nodenames:
.. digraph:: tree
   :caption: 节点名称示例

rankdir = LR;
ranksep = equally;
size = "6,8"
node [ shape="Mrecord"; width="2.5"; fontname = Courier; ];

"/":e -> "cpus":w  
"cpus":e -> "cpu@0":w  
"cpus":e -> "cpu@1":w  
"/":e -> "memory@0":w  
"/":e -> "uart@fe001000":w  
"/":e -> "ethernet@fe002000":w  
"/":e -> "ethernet@fe003000":w

在 :numref:`example-nodenames`：

* 名称为 ``cpu``的节点通过其单位地址值 0 和 1 来区分。  
* 名称为 ``ethernet``的节点通过其单位地址值 ``fe002000`` 和 ``fe003000`` 来区分。

通用名称建议
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

节点的名称应具有一定的通用性，反映设备的功能而非其具体的编程模型。适当的情况下，名称应选择以下选项之一：

.. FIXME 应说明每个节点名称适用的时机

.. hlist::
   :columns: 3

   * adc  
   * accelerometer  
   * 空气污染传感器  
   * atm  
   * 音频编解码器  
   * 音频控制器  
   * 背光  
   * 蓝牙  
   * 总线  
   * 缓存控制器  
   * 摄像头  
   * can接口  
   * 充电器  
   * 时钟  
   * 时钟控制器  
   * 二氧化碳传感器  
   * 紧凑型闪存  
   * CPU  
   * 多个CPU  
   * 加密算法  
   * 磁盘  
   * 显示屏  
   * 显示控制器  
   * DMA控制器  
   * DSI  
   * DSP  
   * EEPROM  
   * 电熔丝  
   * 端点  
   * 以太网  
   * 以太网物理层  
   * FDC  
   * 闪存  
   * GNSS  
   * GPIO  
   * GPU  
   * 陀螺仪  
   * HDMI  
   * 硬件锁  
   * I2C接口  
   * I2C多路复用器  
   * IDE接口  
   * 中断控制器  
   * IOMMU  
   * ISA总线  
   * 键盘  
   * 按键  
   * 键位  
   * LCD控制器  
   * LED灯  
   * 多个LED灯  
   * LED控制器  
   * 光敏传感器  
   * LoRa通信模块  
   * 磁力计  
   * 邮箱  
   * MDIO接口  
   * 内存  
   * 内存控制器  
   * MMCC  
   * MMCC插槽  
   * 鼠标  
   * Nand控制器  
   * NVRAM  
   * 振荡器  
   * 并行接口  
   * PC卡  
   * PCI接口  
   * PCI-E总线  
   * 物理层模块  
   * Pinctrl控制器  
   * PMIC模块  
   * PMU模块  
   * 端口接口  
   * 多个端口  
   * 电源监控器  
   * PWM控制器  
   * 稳压器  
   * 复位控制器  
   * RNG接口  
   * RTC时钟模块  
   * SATA接口  
   * SCSI总线  
   * 串行通信接口  
   * 声音输出接口  
   * SPI接口  
   * SPMI模块  
   * SRAM控制器  
   * SSI控制器  
   * 系统控制接口  
   * 温度传感器  
   * 计时器  
   * 触摸屏  
   * TPM安全模块  
   * UFSHC接口  
   * USB接口  
   * USB集线器  
   * USB物理层模块  
   * 振动传感器  
   * 视频编解码器  
   * VME架构  
   * 看门狗模块  
   * WIFI接口

路径名称
~~~~~~~~~~

设备树中的节点可以通过指定从根节点开始，经过所有子节点，直到目标节点的完整路径来唯一标识。

指定设备路径的规范如下：

    ``/node-name-1/node-name-2/node-name-N``

例如，在:numref:`example-nodenames`中，通往CPU #1的设备路径为：

    ``/cpus/cpu@1``

根节点的路径是 /。

如果节点的完整路径明确无误，则可以省略单位地址。

如果客户端程序遇到歧义路径，其行为是未定义的。

属性
~~~~~~~~~~

设备树中的每个节点都包含描述其特性的属性。这些属性由名称和值组成。

属性名称
^^^^^^^^^^^^^^

属性名称是由 1 到 31 个字符组成的字符串，这些字符来自 :numref:`property-name-characters` 中显示的字符。

.. tabularcolumns:: | c p{8cm} |
.. _property-name-characters:
.. table:: Valid characters for property names

======== ================  
字符描述  
======== ================  
``0-9``     数字  
``a-z``    小写字母  
``A-Z``    大写字母  
``,``     逗号  
``.``     句号  
``_``     下划线  
``+``     加号  
``?``     问号  
``#``     井号  
``-``     破折号  
======== ================

非标准属性名称应指定一个唯一的字符串前缀，例如股票代码，以标识定义该属性的公司或组织的名称。示例：

| ``fsl,channel-fifo-len`` |
| ``ibm,ppc-interrupt-server#s`` |
| ``linux,network-index`` |

.. _sect-property-values:

属性值
^^^^^^^^^^^^^^^

属性值是一个包含零个或多个字节的数组，其中包含了与该属性相关的信息。

如果属性用于传达真/假信息，则可能为空。在这种情况下，属性的存在与否足以描述其含义。

:numref:`property-values-table` 描述了由 |spec| 定义的基本值类型集合。

.. tabularcolumns:: | p{4cm} p{12cm} |
.. _property-values-table:
.. table:: Property values
   :class: 长表

======================= ==================================================================
值                        描述
======================= ==================================================================
``<empty>``             值为空。用于传达真偽信息，当属性本身的存在或缺失能够充分说明时。
``<u32>``                大端格式的32位整数。示例：32位值0x11223344在内存中的表示形式为：


:::


                                  address    11
                                  address+1  22
                                  address+2  33
                                  address+3  44
   ``<u64>``               表示大端格式的64位整数。它由两个``<u32>``值组成，其中第一个值包含整数的最高有效位，第二个值包含最低有效位。

示例：64位值 0x1122334455667788 将表示为两个单元格，即：``<0x11223344 0x55667788>``。

该值将在内存中表示为：

:::


                                   地址   11
                                  地址+1   22
                                  地址+2   33
                                  地址+3   44
                                  地址+4   55
                                  地址+5   66
                                  地址+6   77
                                  地址+7   88
   ``<string>``             字符串可打印且以空字符结尾。例如，字符串“hello”在内存中的表示形式为：

:::


                                   地址  68  'h'
                                 地址+1  65  'e'
                                 地址+2  6C  'l'
                                 地址+3  6C  'l'
                                 地址+4  6F  'o'
                                 地址+5  00  '\0'
   ``<prop-encoded-array>`` 格式特定于该属性。请参阅属性定义。
   ``<phandle>``           一个``<u32>``值。*phandle*值是引用设备树中另一个节点的方式。任何可以引用的节点都定义了一个具有唯一``<u32>``值的phandle属性。这个编号用于具有phandle值类型的属性的值。
   ``<stringlist>``         一个由``<string>``值连接而成的列表。

示例：字符串列表“hello”，“world”在内存中的表示方式如下：

:::


                                     地址  68  'h'
                                    地址+1  65  'e'
                                    地址+2  6C  'l'
                                    地址+3  6C  'l'
                                    地址+4  6F  'o'
                                    地址+5  00  '\0'
                                    地址+6  77  'w'
                                    地址+7  6f  'o'
                                    地址+8  72  'r'
                                    地址+9  6C  'l'
                                  地址+10  64  'd'
                                  地址+11  00  '\0'
   ======================== ==================================================================

.. _sect-standard-properties:

标准属性
-------------------

|spec| 规定了设备节点的标准属性集。这些属性在本节中有详细说明。
由 |spec| 定义的设备节点（参见 :numref:`Chapter %s <chapter-device-node-requirements>`）可能规定了关于使用标准属性的额外要求或限制。
:numref:`Chapter %s <chapter-device-bindings>` 描述了特定设备的表示方式，并可能还规定了额外的要求。

.. note:: All examples of devicetree nodes in this document use the
   :abbr:`DTS (Devicetree Source)` 用于指定节点和属性的格式。

.. _sect-standard-properties-compatible:

兼容
~~~~~~~~~~

属性名称：``compatible``

值类型：``<stringlist>``

描述：

*兼容*属性值由一个或多个字符串组成，这些字符串定义了设备的特定编程模型。客户端程序应使用此字符串列表来选择设备驱动程序。该属性值由一系列以空字符结尾的字符串串联而成，按从最具体到最通用的顺序排列。它们使设备能够表达其与类似设备系列的兼容性，从而允许单个设备驱动程序适用于多种设备。

推荐格式为 ``"manufacturer,model"``，其中：
``manufacturer`` 是描述制造商名称的字符串（例如股票代码），而 ``model`` 则指定型号编号。

兼容字符串应仅由小写字母、数字和破折号组成，并且必须以字母开头。通常，仅在供应商前缀之后使用单个逗号。不应使用下划线。

示例：

   ``compatible = "fsl,mpc8641", "ns16550";``

在这个示例中，操作系统会首先尝试查找支持 fsl,mpc8641 的设备驱动程序。如果找不到该驱动程序，它将尝试查找支持更通用 ns16550 设备类型的驱动程序。

模型
~~~~~

属性名称：``model``

值类型：``<string>``

描述：

该模型属性值是一个 ``<string>``，它指定了设备的制造商型号。

推荐格式为：``"manufacturer,model"``，其中
``manufacturer`` 是描述制造商名称的字符串（例如股票代码），模型则指型号编号。

示例：

   ``model = "fsl,MPC8349EMITX";``

.. _sect-standard-properties-phandle:

phandle
~~~~~~~

属性名称：``phandle``

值类型：``<u32>``

描述：

*phandle* 属性指定了一个节点在设备树中唯一的数值标识符。其他需要引用该属性所关联节点的节点会使用 *phandle* 属性值。

示例：

请参阅以下设备树摘录：

.. code-block:: dts

      pic@10000000 {
         phandle = <1>;
         interrupt-controller;
         reg = <0x10000000 0x100>;
      };

定义了值为 1 的 *phandle*。另一个设备节点可以引用值为 1 的 pic 节点：

.. code-block:: dts

      another-device-node {
        interrupt-parent = <1>;

.. note:: Older versions of devicetrees may be encountered that contain a
该属性的已弃用形式称为 __RST_PLH_0099℃。为了兼容性，如果不存在 ``phandle`` 属性，客户端程序可能需要支持 __RST_PLH_0100℃。这两个属性的含义和用法相同。

.. note:: Most devicetrees in :abbr:`DTS (Device Tree Syntax)` (see
   :numref:`Chapter %s <chapter-devicetree-source-format>`) 将不包含
   显式的 phandle 属性。当 DTS 被编译为二进制 DTB 格式时，DTC 工具会自动插入
   ``phandle`` 属性。

状态
~~~~~~

属性名称：``status``

值类型：``<string>``

描述：

``status`` 属性表示设备的运行状态。如果不存在 ``status`` 属性，则应视为该属性存在，其值为 ``"okay"``。
有效值在 :numref:`table-prop-status-values` 中有列出和定义。

.. tabularcolumns:: | l J |
.. _table-prop-status-values:
.. table:: Values for status property

============= ==============================================================
值              描述
============= ==============================================================
``"okay"``     表示设备正在运行。
-------------- --------------------------------------------------------------
``"disabled"`` 表示设备目前未运行，但未来可能会运行（例如，某些部件未连接或关闭）。

请参考设备绑定文档，了解“禁用”对于特定设备的含义。
------------- --------------------------------------------------------------
``"reserved"`` 表示设备正在运行，但不应使用。这通常用于由其他软件组件控制的设备，例如平台固件。
------------- --------------------------------------------------------------
``"fail"`` 表示设备无法运行。检测到严重的错误，如果不进行修理，设备不太可能恢复正常运行。
------------- --------------------------------------------------------------
``"fail-sss"`` 表示设备无法运行。检测到严重的错误，如果不进行修理，设备不太可能恢复正常运行。值中的*sss*部分特定于该设备，表示检测到的错误状态。
============== ==============================================================

#address-cells 和 #size-cells
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

属性名称：``#address-cells``、``#size-cells``

值类型：``<u32>``

描述：

*#address-cells* 和 *#size-cells* 属性可用于 devicetree 层次结构中包含子节点的任何设备节点，并描述子设备节点应如何被寻址。*#address-cells* 属性定义了用于编码子节点 *reg* 属性中地址字段的 ``<u32>`` 单元格数量。*#size-cells* 属性定义了用于编码子节点 *reg* 属性中大小字段的 ``<u32>`` 单元格数量。

*#address-cells* 和 *#size-cells* 属性不会从设备树中的祖先继承。它们必须被明确定义。

符合 |spec| 标准的启动程序应在所有具有子节点的节点上提供 *#address-cells* 和 *#size-cells*。

如果缺失，客户端程序应假设 *#address-cells* 的默认值为 2，*#size-cells* 的值为 1。

示例：

请参阅以下设备树摘录：

.. code-block:: dts

      soc {
         #address-cells = <1>;
         #size-cells = <1;

         serial@4600 {
            compatible = "ns16550";
            reg = <0x4600 0x100>;
            clock_frequency = <0>;
            interrupts = <0xA 0x8>;
            interrupt_parent = <&ipic>;
         };
      };

在本示例中，``soc``节点的*#address-cells*和*#size-cells*属性均被设置为1。此设置表示需要一个单元格来表示地址，并且需要一个单元格来表示该节点子节点的大小。

串行设备的 *reg* 属性必须遵循父节点（``soc``）中设定的规范——其地址由单个单元格表示（0x4600），大小也由单个单元格表示（0x100）。

reg
~~~

属性名称：``reg``

属性值：``<prop-encoded-array>``以任意数量的(*地址*, *长度*)对形式进行编码。

描述：

*reg* 属性描述了设备资源在其父总线定义的地址空间中的地址。通常，这指的是内存映射的 I/O 寄存器块的偏移量和长度，但在某些类型的总线中可能有不同的含义。根节点定义的地址空间中的地址是 CPU 实际地址。

该值是一个 *<prop-encoded-array>*，由任意数量的地址与长度对组成，即 *<address length>*。指定地址和长度所需的 *<u32>* 个单元取决于总线类型，具体由设备节点父节点的 *#address-cells* 和 *#size-cells* 属性决定。如果父节点将 *#size-cells* 的值指定为 0，则 *reg* 值中的长度字段将被省略。

示例：

假设芯片级系统中的某个设备拥有两个寄存器块，一个位于 SOC 的 0x3000 偏移处，大小为 32 字节；另一个位于 0xFE00 偏移处，大小为 256 字节。*reg* 属性将按以下方式编码（假设 *#address-cells* 和 *#size-cells* 的值为 1）：

      ``reg = <0x3000 0x20 0xFE00 0x100>;``

.. _sect-standard-properties-virtual-reg:

虚拟寄存器
~~~~~~~~~~~

属性名称：``virtual-reg``

值类型：``<u32>``

描述：

*virtual-reg* 属性指定了一个有效地址，该地址映射到设备节点中 *reg* 属性所指定的第一个物理地址。此属性使引导程序能够为客户端程序提供已设置的虚拟到物理的映射关系。

.. _sect-standard-properties-ranges:

范围
~~~~~~

属性名称：``ranges``

值类型：以任意数量的(*子总线地址*、*父总线地址*、*长度*)三元组形式编码的 ``<empty>`` 或 ``<prop-encoded-array>``。

描述：

*ranges* 属性提供了一种定义总线地址空间（子地址空间）与总线节点父节点地址空间（父地址空间）之间映射或转换的方法。

*ranges* 属性的值格式为任意数量的(*child-bus-address*、*parent-bus-address*、*length*)三元组。

   * *子总线地址*是子总线地址空间内的物理地址。表示该地址的单元数量取决于总线类型，可通过此节点的*#address-cells*属性来确定（即出现*ranges*属性的节点）。
   * *父总线地址*是父总线地址空间内的物理地址。表示父地址的单元数量也取决于总线类型，可通过定义父地址空间的节点的*#address-cells*属性来确定。
   * *长度*指定了子总线地址空间中范围的大小。表示该大小的单位数量可通过此节点的*#size-cells*属性来确定（即出现*ranges*属性的节点）。

如果属性被定义为 ``<empty>`` 值，则表示父地址空间和子地址空间相同，无需进行地址转换。

如果某个属性不存在于总线节点中，则假定该节点的子节点与父地址空间之间不存在映射关系。

地址转换示例：

.. code-block:: dts

       soc {
          compatible = "simple-bus";
          #address-cells = <1>;
          #size-cells = <1>;
          ranges = <0x0 0xe0000000 0x00100000>;

          serial@4600 {
             device_type = "serial";
             compatible = "ns16550";
             reg = <0x4600 0x100>;
             clock_frequency = <0>;
             interrupts = <0xA 0x8>;
             interrupt_parent = <&ipic>;
          };
       };

``soc`` 节点指定了 *range* 属性。

      ``<0x0 0xe0000000 0x00100000>;``

此属性值指定，对于 1024 KB 范围的地址空间，物理地址为 0x0 的子节点映射到父地址 0xe0000000。通过这种映射，``serial`` 设备节点可以通过在 0xe0004600 地址进行加载或存储来访问，该地址是 *reg* 中指定的 0x4600 偏移量加上 *ranges* 中指定的 0xe0000000 映射。

dma-ranges
~~~~~~~~~~

属性名称：``dma-ranges``

值类型：以任意数量的(*子总线地址*、*父总线地址*、*长度*)三元组形式编码的 ``<empty>`` 或 ``<prop-encoded-array>``。

描述：

*dma-ranges* 属性用于描述内存映射总线的直接内存访问（DMA）结构，该总线的设备树父节点可以从总线发起的 DMA 操作中被访问。它提供了一种定义总线物理地址空间与总线父节点的物理地址空间之间映射或转换的方法。

*dma-ranges* 属性的值格式为任意数量的三元组（(*child-bus-address*、*parent-bus-address*、
*length*）。每个指定的三元组描述一个连续的 DMA 地址范围。

   * *child-bus-address* 是子总线地址空间内的物理地址。表示该地址的单元数量取决于总线类型，可通过此节点的 *#address-cells* 属性来确定（即出现 *dma-ranges* 属性的节点）。
   * *parent-bus-address* 是父总线地址空间内的物理地址。表示父地址的单元数量取决于总线类型，可通过定义父地址空间的节点的 *#address-cells* 属性来确定。
   * *length* 指定了子节点地址空间中该范围的大小。表示该大小范围的单元数量可通过此节点的 *#size-cells* 属性来确定（即出现 dma-ranges 属性的节点）。

dma-coherent
~~~~~~~~~~~~

属性名称：``dma-coherent``

值类型：``<empty>``

描述：  
对于默认情况下不支持同步I/O的架构，*dma-coherent* 属性用于表明设备能够执行同步DMA操作。某些架构默认支持同步DMA，因此此属性不适用。

dma-noncoherent
~~~~~~~~~~~~

属性名称：``dma-noncoherent``

值类型：``<empty>``

描述：  
对于默认情况下支持非同步I/O的架构，*dma-noncoherent* 属性用于指示设备无法执行同步DMA操作。某些架构默认支持非同步DMA，因此此属性不适用。

名称（已弃用）
~~~~~~~~~~~~~~~~~

属性名称：``name``

值类型：``<string>``

描述：

*name* 属性是一个字符串，用于指定节点的名称。此属性已过时，不推荐使用。不过，在那些不符合 |spec| 标准的旧版设备树中仍可能使用它。操作系统应根据节点名称中的 *node-name* 组件来确定节点的名称（参见 :numref:`sect-node-names`）。

设备类型（已弃用）
~~~~~~~~~~~~~~~~~~~~~~~~

属性名称：``device_type``

值类型：``<string>``

描述：

*device_type* 属性在 IEEE 1275 中被用于描述设备的 FCode 编程模型。由于 |spec| 没有 FCode，该属性的新用法已过时，仅应在 ``cpu`` 和 ``memory`` 节点中使用，以与基于 IEEE 1275 的设备树兼容。

.. _sect-interrupts:

中断与中断映射
--------------------------------

|spec| 采用 *Open Firmware Recommended Practice: Interrupt Mapping, Version 0.9* [b7]_ 中规定的中断表示模型。在设备树中，存在一个逻辑中断树，用于表示平台硬件中的中断层次结构和路由方式。虽然通常被称为中断树，但从技术上讲，它更是一个有向无环图。

中断源与中断控制器的物理连接在设备树中通过 *interrupt-parent* 属性表示。代表产生中断的设备的节点包含 *interrupt-parent* 属性，该属性具有指向其中断被路由到的设备的 *phandle* 值，通常是中断控制器。如果产生中断的设备没有 *interrupt-parent* 属性，则其中断父级默认为其设备树父级。

每个中断生成设备都包含一个 *interrupts* 属性，其值描述了该设备的一个或多个中断源。每个源都通过称为 *interrupt specifier* 的信息来表示。*interrupt specifier* 的格式和含义取决于中断域的特性，即它依赖于其中断域根节点上的属性。*#interrupt-cells* 属性由中断域的根节点使用，用于定义编码一个中断specifier所需的 ``<u32>`` 值的数量。例如，对于 Open PIC 中断控制器，中断specifier 包含两个32位值，包括中断编号以及中断的级别/状态信息。

中断域是解释中断指定符的上下文。该域的根节点要么是（1）一个中断控制器，要么是（2）一个中断连接体。

#. 中断控制器是一种物理设备，需要驱动程序来处理通过它路由的中断。它也可能级联到另一个中断域。当设备树中某个节点存在 *interrupt-controller* 属性时，即可确定该节点为中断控制器。

#. 一个*中断关联*定义了从一个中断域到另一个中断域的映射。这种映射基于特定于该域和特定于总线的信息。这种跨域的映射是通过*中断映射*属性来实现的。例如，一个PCI控制器设备节点可以是一个中断关联，它定义了从PCI中断命名空间（INTA、INTB等）到具有中断请求号（IRQ）的中断控制器的映射。

中断树的根节点是在遍历中断树时，遇到没有 *interrupts* 属性的中断控制器节点且没有显式中断父节点时确定的。

有关显示中断父关系的设备树图形表示示例，请参阅 :numref:`example-interrupt-tree`。它展示了设备树的自然结构以及每个节点在逻辑中断树中的位置。

.. _example-interrupt-tree:
.. digraph:: tree
   :caption: 中断树示例

rankdir = LR  
ranksep = "1.5"  
size = "6,8"  
edge [ dir="none" ]  
node [ shape="Mrecord" width="2.5" ]

   subgraph cluster_devices {
      label = "Devicetree"
      graph [ style = dotted ]
      "soc" [ ]
      "device1" [ label = "device1 | interrupt-parent=\<&open-pic\>" ]
      "device2" [ label = "device2 | interrupt-parent=\<&gpioctrl\>" ]
      "pci-host" [ label = "pci-host | interrupt-parent=\<&open-pic\>" ]
      "slot0" [ label = "slot0 | interrupt-parent=\<&pci-host\>" ]
      "slot1" [ label = "slot1 | interrupt-parent=\<&pci-host\>" ]
      "simple-bus" [ label = "simple-bus" ]
      "gpioctrl" [ label = "gpioctrl | interrupt-parent=\<&open-pic\>" ]
      "device3" [ label = "device3 | interrupt-parent=\<& gpioctrl\>" ]
      }

      edge [dir=back color=blue]
      "soc":e -> "device1":w
      "soc":e -> "device2":w
      "soc":e -> "open-pic":w
      "soc":e -> "pci-host":w
      "soc":e -> "simple-bus":w
      "pci-host":e -> "slot0":w
      "pci-host":e -> "slot1":w
      "simple-bus":e -> "gpioctrl":w
      "simple-bus":e -> "device3":w
   }

   subgraph cluster_interrupts {
      label = "中断树"
      graph [ style = dotted ]
```

“i-open-pic” [ 标签 = “open-pic | 中断树的根节点” ]
“i-pci-host” [ 标签 = “pci-host | 连接节点” ]
“i-gpioctrl” [ 标签 = “gpioctrl | 连接节点” ]
“i-device1” [ 标签 = “device1” ]
“i-device2” [ 标签 = “device2” ]
“i-device3” [ 标签 = “device3” ]
“i-slot0” [ 标签 = “slot0” ]
“i-slot1” [ 标签 = “slot1” ]

      edge [dir=back color=green]
      "i-open-pic":e -> "i-device1":w
      "i-open-pic":e -> "i-pci-host":w
      "i-open-pic":e -> "i-gpioctrl":w
      "i-pci-host":e -> "i-slot0":w
      "i-pci-host":e -> "i-slot1":w
      "i-gpioctrl":e -> "i-device2":w
      "i-gpioctrl":e -> "i-device3":w
   }

   subgraph {
      edge [color=red, style=dotted, constraint=false]
      "open-pic" -> "i-open-pic"
      "gpioctrl":w -> "i-gpioctrl"
      "pci-host" -> "i-pci-host"
      "slot0":e -> "i-slot0":e
      "slot1":e -> "i-slot1":e
      "device2":e -> "i-device2":w
      "device3":e -> "i-device3":e
   }


在 :numref:`example-interrupt-tree` 所示的示例中：

* ``open-pic``中断控制器是中断树的根节点。
* 中断树根节点有三个子节点——这些设备将它们的中断直接路由到``open-pic``。

  * device1  
  * PCI 主机控制器  
  * GPIO 控制器

* 存在三个中断域；一个位于 ``open-pic``节点，
一个位于 ``PCI host bridge``节点，另一个位于
``GPIO Controller``节点。
* 有两个连接节点；一个位于 ``PCI host bridge``节点，另一个位于
``GPIO controller``节点。

中断生成设备的属性
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

中断
^^^^^^^^^^

属性：``interrupts``

值类型：``<prop-encoded-array>``以任意数量的中断指定符进行编码

描述：

设备节点的*中断*属性定义了该设备产生的中断数量。*中断*属性的值由任意数量的中断指定符组成。中断指定符的格式由中断域根的定义决定。

*中断*由*中断扩展*属性替代，通常只能使用其中一种。

示例：

在开放式的 PIC 兼容中断领域中，中断指定符的常见定义由两部分组成：中断编号和级别/状态信息。请参见以下示例，该示例定义了一个单独的中断指定符，其中断编号为 0xA，级别/状态编码为 8。

      ``interrupts = <0xA 8>;``

interrupt-parent
^^^^^^^^^^^^^^^^

属性：``interrupt-parent``

值类型：``<phandle>``

描述：

由于中断树中的节点层次结构可能与设备树不匹配，因此提供了*interrupt-parent*属性，以便明确指定中断父节点的定义。该属性的值为中断父节点的 phandle。如果某个设备缺少此属性，则假定其中断父节点为其设备树父节点。

interrupts-extended
^^^^^^^^^^^^^^^^^^^

属性：``interrupts-extended``

值类型：``<phandle> <prop-encoded-array>``

描述：

*interrupts-extended* 属性列出了设备产生的中断。当设备连接到多个中断控制器时，应使用 *interrupts-extended* 而非 *interrupts*，因为后者为每个中断指定符编码了一个父 phandle。

示例：

此示例展示了如何将具有两个中断输出的设备连接到两个独立的中断控制器，并使用 *interrupts-extended* 属性来描述这种连接方式。
``pic`` 是一个具有 *#interrupt-cells* 指定为 2 的中断控制器，而 ``gic`` 则是一个具有 *#interrupts-cells* 指定为 1 的中断控制器。

      ``interrupts-extended = <&pic 0xA 8>, <&gic 0xda>;``

*中断*和*中断扩展*属性是相互排斥的。设备节点应仅使用其中一种，而不能同时使用两种。只有在需要与不理解*中断扩展*的软件兼容时，才允许同时使用两者。如果同时存在*中断扩展*和*中断*属性，则*中断扩展*具有优先权。

中断控制器属性
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

#interrupt-cells
^^^^^^^^^^^^^^^^

属性：``#interrupt-cells``

值类型：``<u32>``

描述：

*#interrupt-cells* 属性定义了为中断域编码中断指定符所需的单元数量。

中断控制器
^^^^^^^^^^^^^^^^^^^^

属性：``interrupt-controller``

值类型：``<empty>``

描述：

具有 *interrupt-controller* 属性的节点被定义为中断控制器节点。

中断连接属性
~~~~~~~~~~~~~~~~~~~~~~~~~~

中断连接节点应具有 *#interrupt-cells* 属性。

interrupt-map
^^^^^^^^^^^^^

属性：``interrupt-map``

值类型：``<prop-encoded-array>``被编码为任意数量的中断映射条目。

描述：

*中断映射*是节点上的一个属性，它连接了一个中断域与一组父中断域，并指定了子域中的中断指示符如何映射到相应的父域。

中断映射表是一个表格，每行包含一个映射条目，由五个组件组成：子单元地址、子中断指定符、中断父单元、父单元地址以及父中断指定符。

子单元地址  
被映射的子节点的单元地址。指定此地址所需的 32 位单元数量，由子节点所在的总线节点的 *#address-cells* 属性说明。

子节点中断指定符
        被映射的子节点的中断指定符。指定此组件所需的 32 位单元数量由该节点的 *#interrupt-cells* 属性决定——包含 *interrupt-map* 属性的关联节点即为该节点。

interrupt-parent  
一个单一的 *<phandle>* 值，指向子域所映射到的中断父设备。

父单元地址  
中断父单元的域中的单元地址。指定此地址所需的 32 位单元数量由 interrupt-parent 字段所指向的节点的 *#address-cells* 属性描述。

父中断指定符  
父域中的中断指定符。指定此组件所需的 32 位单元数量由中断父字段所指向的节点中的 *#interrupt-cells* 属性描述。

查找操作是通过将单元地址/中断标识符对与中断映射中的子组件进行匹配来完成的。由于单元中断标识符中的一些字段可能不相关，因此在查找之前会应用一个掩码。该掩码定义在 *interrupt-map-mask* 属性中（参见 :numref:`sect-interrupt-map-mask`）。

.. note:: Both the child node and the interrupt parent node are required to 定义了 *#address-cells* 和 *#interrupt-cells* 属性。如果不需要单元地址组件，则必须明确将 *#address-cells* 定义为零。

.. _sect-interrupt-map-mask:

interrupt-map-mask
^^^^^^^^^^^^^^^^^^

属性：``interrupt-map-mask``

值类型：以位掩码形式编码的 ``<prop-encoded-array>``

描述：

在中断树中，为某个节点指定了*interrupt-map-mask*属性。该属性定义了一个掩码，将其与在*interrupt-map*属性所指定的表中查询到的传入单元中断标识符进行按位与运算。

#interrupt-cells
^^^^^^^^^^^^^^^^

属性：``#interrupt-cells``

值类型：``<u32>``

描述：

*#interrupt-cells* 属性定义了为中断域编码中断指定符所需的单元数量。

中断映射示例
~~~~~~~~~~~~~~~~~~~~~~~~~

以下内容展示了带有 PCI 总线控制器的设备树片段的表示方式，以及用于描述两个 PCI 插槽（IDSEL 0x11、0x12）中断路由的示例中断映射。第 1 和 2 个插槽的 INTA、INTB、INTC 和 INTD 引脚连接到 Open PIC 中断控制器。

.. _example-interrupt-mapping:

.. code-block:: dts

   soc {
      compatible = "simple-bus";
      #address-cells = <1>;
      #size-cells = <1>;

open_pic: interrupt-controller@13370000 {  
         reg = <0x13370000 0x100>;  
         clock-frequency = <0>;  
         interrupt-controller;  
         #address-cells = <0>;  
         #interrupt-cells = <2>;  
     };  


      pci: pci@47110000 {
         reg = <0x47110000 0x100>;
         #interrupt-cells = <1>;
         #size-cells = <2>;
         #address-cells = <3>;
         interrupt-map-mask = <0xf800 0 0 7>;
         interrupt-map = <
            /* IDSEL 0x11 - PCI slot 1 */
            0x8800 0 0 1 &open_pic 2 1 /* INTA */
            0x8800 0 0 2 &open_pic 3 1 /* INTB */
            0x8800 0 0 3 &open_pic 4 1 /* INTC */
            0x8800 0 0 4 &open_pic 1 1 /* INTD */
            /* IDSEL 0x12 - PCI slot 2 */
            0x9000 0 0 1 &open_pic 3 1 /* INTA */
            0x9000 0 0 2 &open_pic 4 1 /* INTB */
            0x9000 0 0 3 &open_pic 1 1 /* INTC */
            0x9000 0 0 4 &open_pic 2 1 /* INTD */
         >;
      };
   };

其中一个开放 PIC 中断控制器被表示为具有 *interrupt-controller* 属性的中断控制器。

中断映射表中的每一行由五个部分组成：子单元地址和中断指定符，该指定符被映射到具有指定父单元地址和中断指定符的*中断父节点*。

* 例如，中断映射表的第一行指定了插槽 1 的 INTA 映射。该行的组成部分如下所示

| 子单元地址：``0x8800 0 0`` |
| 子中断说明符：``1`` |
| 中断父级：``&open-pic`` |
| 父单元地址：（因开放 PIC 节点中包含 ``#address-cells = <0>``，故为空） |
| 父中断说明符：``2 1`` |

  * 子单元地址为 ``<0x8800 0 0>``。该值由三个32位单元编码，其确定方式取决于PCI控制器中的 *#address-cells* 属性的值（值为3）。这三个单元代表了根据PCI总线绑定描述得出的PCI地址。

    * 编码包括总线编号（0x0 << 16）、设备编号（0x11 << 11）以及功能编号（0x0 << 8）。

  * 子中断规范为 ``<1>``，它按照 PCI 绑定规定指定了 INTA。这需要一个由 PCI 控制器 *#interrupt-cells* 属性指定的 32 位单元（值为 1），该控制器就是子中断域。

  * 中断父级由一种 phandle 指定，该 phandle 指向插槽的中断父级，即 Open PIC 中断控制器。

  * 父节点没有单位地址，因为父中断域（即开放 PIC 节点）的*#address-cells*值为 ``<0>``。

  * 父中断指定符为 ``<2 1>``。表示中断指定符的单元格数量（两个单元格）由中断父节点上的 *#interrupt-cells* 属性决定，该属性位于 open-pic 节点中。

    * 值 ``<2 1>``是由设备绑定为Open PIC中断控制器指定的值（参见:numref:`sect-bindings-simple-bus`）。值``<2>``指定了中断控制器上的物理中断源编号，INTA与之相连。值``<1>``指定了电平/感应编码。

在此示例中，中断映射掩码属性的值为 ``<0xf800
0 0 7>``。在执行对*中断映射*表的查找之前，该掩码会被应用于子单元中断指定符。

为了查找 IDSEL 0x12（插槽 2），功能 0x3 对应的 INTB 开放中断源编号，需执行以下步骤：

*  子单元地址和中断指定符构成值
   ``<0x9300 0 0 2>``。

   *  地址的编码包括总线编号（0x0 << 16）、设备编号（0x12 << 11）以及功能编号（0x3 << 8）。

   *  中断指定值为 2，这是根据 PCI 规范对 INTB 的编码方式。

*  当使用中断映射掩码值 ``<0xf800 0 0 7>``时，结果为 ``<0x9000 0 0 2>``。

*  该结果可在*中断映射表*中查找，该表与父中断指定符``<4 1>``相对应。

.. _sect-nexus:

Nexus 节点与指定器映射
---------------------------------

Nexus 节点属性
~~~~~~~~~~~~~~~~~~~~~

节点应具备 *#<specifier>-cells* 属性，其中 <specifier> 是某些规范名称，例如 'gpio'、'clock'、'reset' 等。

<specifier>-map
^^^^^^^^^^^^^^^

属性：``<specifier>-map``

值类型：``<prop-encoded-array>``被编码为任意数量的指定器映射条目。

描述：

*A<specifier>-map* 是节点中的一项属性，它连接了一个规范域与一组父规范域，并描述了子域中的规范如何映射到各自的父域。

该映射是一个表格，其中每一行都是一个映射条目，由三个组成部分构成：*子规范器*、*规范器父级*和*父规范器*。

子指定符  
正在映射的子节点的指定符。指定此组件所需的 32 位单元数量由该节点的 *#<specifier>-cells* 属性描述——包含 *<specifier>-map* 属性的关联节点即为该节点。

specifier parent  
一个单一的 *<phandle>* 值，指向子域所映射到的规范父项。

父指定符  
父域中的指定符。指定此组件所需的 32 位单元数量由指定符父节点的 *#<specifier>-cells* 属性描述。

查找操作是通过将指定符与映射表中的子指定符进行匹配来完成的。由于指定符中的某些字段可能不相关或需要修改，因此在执行查找之前会应用一个掩码。该掩码定义在 *<specifier>-map-mask* 属性中（参见 :numref:`sect-specifier-map-mask`）。

同样，当指定符被映射时，单位指定符中的某些字段可能需要保持不变，并从子节点传递到父节点。在这种情况下，可以指定一个 *<specifier>-map-pass-thru* 属性（参见 :numref:`sect-specifier-map-pass-thru`），以对子指定符应用掩码，并将与父单位指定符匹配的任何位复制过来。

.. _sect-specifier-map-mask:

<specifier>-map-mask
^^^^^^^^^^^^^^^^^^^^

属性：``<specifier>-map-mask``

值类型：以位掩码形式编码的 ``<prop-encoded-array>``

描述：

对于关联节点，可以指定一个*<specifier>-map-mask*属性。该属性用于定义一个掩码，并将其与在*<specifier>-map-*属性所指定的表中查找的子单元指定符进行AND运算。如果未指定此属性，则假定该掩码为所有位都设置为1的掩码。

.. _sect-specifier-map-pass-thru:

<specifier>-map-pass-thru
^^^^^^^^^^^^^^^^^^^^^^^^^

属性：``<specifier>-map-pass-thru``

值类型：以位掩码形式编码的 ``<prop-encoded-array>``

描述：

对于关联节点，可以指定一个*A<specifier>-map-pass-thru*属性。该属性定义了一个掩码，应用于在*A<specifier>-map*属性所指定的表中查询到的子单元指定器。子单元指定器中与掩码匹配的所有位都会被复制到父指定器中。如果未指定此属性，则默认掩码为无位设置的掩码。

#<specifier>-cells
^^^^^^^^^^^^^^^^^^

属性：``#<specifier>-cells``

值类型：``<u32>``

描述：

*#<specifier>-cells* 属性定义了编码某个领域规范所需的单元格数量。

规范映射示例
~~~~~~~~~~~~~~~~~~~~~~~~~

以下内容展示了设备树中包含两个 GPIO 控制器的片段表示方式，以及用于描述通过板上的连接器将几个 GPIO 控制器上的引脚连接到设备的示例规范映射。扩展设备节点位于连接器节点的一侧，而包含两个 GPIO 控制器的 SoC 则位于连接器的另一侧。

.. _example-specifier-mapping:

.. code-block:: dts

        soc {
                soc_gpio1: gpio-controller1 {
                        #gpio-cells = <2>;
                };

soc_gpio2: gpio-controller2 {
                        #gpio-cells = <2>;
                };

连接器: connector {
                #gpio-cells = <2>;
                gpio-map = <0 0 &soc_gpio1 1 0>,
                           <1 0 &soc_gpio2 4 0>,
                           <2 0 &soc_gpio1 3 0>,
                           <3 0 &soc_gpio2 2 0>;
                gpio-map-mask = <0xf 0x0>;
                gpio-map-pass-thru = <0x0 0x1>;
        };

        expansion_device {
                reset-gpios = <&connector 2 GPIO_ACTIVE_LOW>;
        };

gpio-map 表中的每一行由三部分组成：子单元指定符，该指定符映射到一个带有父指定符的 *gpio-controller* 节点。

* 例如，specifier-map 表的第一行指定了连接器上 GPIO 0 的映射关系。该行的组成部分如下所示

| 子指定符: ``0 0`` |
| 指定符父级: ``&soc_gpio1`` |
| 父指定符: ``1 0`` |

  * 子指定符为 ``<0 0>``，它指定了连接器中的 GPIO 0，并带有 *flags* 字段，其值为 ``0``。这需要两个 32 位单元，由连接器节点的 *#gpio-cells* 属性指定，该属性属于子指定符域。

  * 指定符的父节点由一个 phandle 指定，该 phandle 指向连接器的父节点，即 SoC 中的第一个 GPIO 控制器。

  * 父指定符为 ``<1 0>``。表示 gpio 指定符的单元数量（两个单元）由父指定符 soc_gpio1 节点上的 *#gpio-cells* 属性决定。

    * 值 ``<1 0>``是由设备绑定为GPIO控制器指定的值。值 ``<1>``指定了GPIO控制器上连接该连接器上的GPIO 0所对应的GPIO引脚号。值 ``<0>``指定了标志（低电平有效、高电平有效等）。

在此示例中，*gpio-map-mask* 属性的值为 ``<0xf 0>``。该掩码在对 * gpio-map* 表进行查找之前应用于子单元规范器。同样，* gpio-map-pass-thru* 属性的值为 ``<0x0 0x1>``。该掩码在将子单元规范器映射到父单元规范器时应用。此掩码中设置的任何位都会从父单元规范器中清除，并从子单元规范器复制到父单元规范器。

为了从扩展设备的 reset-gpios 属性中查找 GPIO 2 的连接器规范源编号，需执行以下步骤：

*  子指定符构成值 ``<2 GPIO_ACTIVE_LOW>``。

   *  该规范根据 GPIO 绑定规定，使用低电平有效方式对 GPIO 2 进行编码。

*  *gpio-map-mask* 值 ``<0xf 0x0>`` 与子指定符进行 AND 运算，结果为 ``<0x2 0>``。

*  结果可在 * gpio-map* 表中查找，该表与父指定符 ``<3 0>`` 和 &soc_gpio1 *phandle* 对应。

*  *gpio-map-pass-thru* 值 ``<0x0 0x1>`` 被反转并与 * gpio-map* 表中找到的父规范符进行与运算，结果得到 ``<3 0>``。子规范符则与 * gpio-map-pass-thru* 掩码进行与运算，形成 ``<0 GPIO_ACTIVE_LOW>``，随后该值再与清除后的父规范符 ``<3 0>`` 进行或运算，最终得到 ``<3 GPIO_ACTIVE_LOW>``。

*  指定符 ``<3 GPIO_ACTIVE_LOW>``被附加到映射的*phandle*上， resulting in ``<&soc_gpio1 3 GPIO_ACTIVE_LOW>``。