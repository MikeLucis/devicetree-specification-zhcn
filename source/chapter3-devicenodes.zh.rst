.. SPDX-License-Identifier: Apache-2.0

.. _chapter-device-node-requirements:

设备节点要求
========================

基础设备节点类型
----------------------

以下章节规定了符合 |spec| 标准的设备树中所需的基础节点集的要求。

所有设备树都应包含一个根节点，且以下节点必须存在于所有设备树的根节点中：

*  一个 ``/cpus``节点

*  至少包含一个 ``/memory`` 节点

根节点
---------

设备树有一个根节点，所有其他设备节点都是其后代。到达根节点的完整路径是 ``/``。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: Root Node Properties

================== ===== ================= ===============================================  
属性名称              使用值类型                定义  
================== ===== ================= ===============================================  
``#address-cells``      R     ``<u32>``         指定在根节点的子节点中，``<u32>`` 单元的数量，用于表示 ``reg`` 属性中的地址。  
``#size-cells``     R     ``<u32>``        指定在根节点的子节点中，``<u32>`` 单元的数量，用于表示 ``reg`` 属性中的大小。  
``model``           R     ``<string>``      指定一个字符串，用于唯一标识系统板的型号。推荐格式为“制造商，型号”。  
``compatible``      R     ``<stringlist>``      指定与该平台兼容的平台架构列表。操作系统可以使用此属性来选择特定平台的代码。推荐的属性值格式为：

                                               ``"manufacturer,model"``

例如：

                                               ``compatible = "fsl,mpc8572ds"``
   ``serial-number``   O     ``<string>``      指定表示设备序列号的字符串。
   ``chassis-type``    OR    ``<string>``       指定系统外形特征的字符串。该属性值可以是以下之一：

                                               * ``"desktop"``
                                               * ``"laptop"``
                                               * ``"convertible"``
                                               * ``"server"``
                                               * ``"all-in-one"``
                                               * ``"tablet"``
                                               * ``"handheld"``
                                               * ``"handset"``
                                               * ``"watch"``
                                               * ``"embedded"``
                                               * ``"television"``
                                               * ``"spectacles"``
                                               * ``"headset"``
使用说明：R=必填，O=可选，OR=可选但推荐，SD=参见定义
 ===========================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但为可选。

``/aliases`` 节点
-----------------

设备树可能包含一个别名节点（``/aliases``），用于定义一个或多个别名属性。该别名节点应位于设备树的根节点，其节点名称为``/aliases``。

``/aliases`` 节点的每个属性都定义了一个别名。属性名称指定了别名名称，而属性值则指定了设备树中节点的完整路径。例如，属性 serial0 = ``"/simple-bus@fe000000/serial@llc500"`` 定义了别名 ``serial0``。

别名应为由以下字符组成的1到31个字母的小写文本字符串。

.. tabularcolumns:: | c p{8cm} |
.. table:: Valid characters for alias names

======== ================
字符描述
======== ================
0-9       数字
a-z       小写字母
\-        破折号
======== ================

别名值是一个设备路径，以字符串形式编码。该值表示到节点的完整路径，但路径不必指向叶节点。

客户端程序可以使用别名属性名称来引用完整的设备路径，作为其字符串值的一部分或全部。当客户端程序将字符串视为设备路径时，应检测并使用该别名。

**示例**

.. code-block:: dts

    aliases {
        serial0 = "/simple-bus@fe000000/serial@llc500";
        ethernet0 = "/simple-bus@fe000000/ethernet@31c000";
    };

给定别名 ``serial0``，客户端程序可以查看 ``/aliases`` 节点，并确定该别名指的是设备路径 ``/simple-bus@fe000000/serial@llc500``。

``/memory`` 节点
----------------

所有设备树都需要一个内存设备节点，该节点描述了系统的物理内存布局。如果系统拥有多个内存范围，可以创建多个内存节点；或者可以在单个内存节点的*reg*属性中指定这些范围。

节点名称中的*unit-name*组件
（参见 :numref:`sect-node-names`）
应为 ``memory``。

客户端程序可以访问任何未被内存预留覆盖的内存（参见 :numref:`sect-fdt-memory-reservation-block`），并使用其选择的任何存储属性。然而，在更改用于访问真实页面的存储属性之前，客户端程序有责任执行架构和实现要求的行为，可能包括将真实页面从缓存中清除。引导程序负责确保，在不采取与存储属性变更相关的任何行动的情况下，客户端程序能够安全地访问所有内存（包括被内存预留覆盖的内存），即 WIMG = 0b001x。也就是说：

*  必须写入直达数据
*  禁止缓存
*  内存一致性
*  必须是无保护的或已保护的

如果支持 VLE 存储属性，则设置为 VLE=0。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/memory`` Node Properties

======================= ===== ========================= ===============================================
属性名称                使用值类型                        定义
======================= ===== ==================================================================
``device_type``         R      ``<string>``             值应为“内存”
``reg``                 R      ``<prop-encoded-array>`` 由任意数量的地址和大小对组成，用于指定内存范围的物理地址
及大小。
``initial-mapped-area`` O      ``<prop-encoded-array>`` 指定初始映射区域的地址和大小

这是一个属性编码数组，由以下三元组组成：（有效地址、物理地址、大小）。有效地址和物理地址均应为 64 位（``<u64>`` 值），而大小应为 32 位（``<u32>`` 值）。
``hotpluggable``        O      ``<empty>``              指定了操作系统应知晓此内存可能随后会被移除的明确提示。
使用说明：R=必填，O=可选，OR=可选但推荐，SD=参见定义
 =======================================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

``/memory`` 节点与 UEFI
~~~~~~~~~~~~~~~~~~~~~~~~~~

当通过 [UEFI]_ 启动时，系统内存映射是通过 [UEFI]_ § 7.2 中定义的 GetMemoryMap() UEFI 启动时间服务获取的。如果存在 ``/memory`` 节点，操作系统必须忽略它们。

``/memory`` 示例
~~~~~~~~~~~~~~~~~~~~

假设有一个具有以下物理内存布局的 64 位电源系统：

* RAM：起始地址 0x0，长度 0x80000000（2 GB）
* RAM：起始地址 0x100000000，长度 0x100000000（4 GB）

在假设 ``#address-cells = <2>`` 和 ``#size-cells = <2>`` 的情况下，内存节点可以定义如下。

**示例 #1**

.. code-block:: dts

    memory@0 {
        device_type = "memory";
        reg = <0x000000000 0x00000000 0x00000000 0x80000000
               0x000000001 0x00000000 0x00000001 0x00000000>;
    };

**示例 #2**

.. code-block:: dts

    memory@0 {
        device_type = "memory";
        reg = <0x000000000 0x00000000 0x00000000 0x80000000>;
    };
    memory@100000000 {
        device_type = "memory";
        reg = <0x000000001 0x00000000 0x00000001 0x00000000>;
    };

``reg`` 属性用于定义两个内存范围的地址和大小。2 GB I/O 区域将被跳过。请注意，根节点的 ``#address-cells`` 和 ``#size-cells`` 属性指定的值为 2，这意味着需要两个 32-bit 单元来定义内存节点 ``reg`` 属性的地址和长度。

``/reserved-memory`` 节点
-------------------------

保留内存被指定为 ``/reserved-memory`` 节点下的一个节点。操作系统应将其从正常使用范围中排除。可以创建子节点来描述特定的保留（不用于正常使用）内存区域。这些内存区域通常是为了各种设备驱动程序的特殊用途而设计的。

每个内存区域的参数可以通过以下节点编码到设备树中：

/保留内存父节点
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: /reserved-memory Parent Node Properties

================== ===== ================= ===============================================  
属性名称              使用值类型                定义  
================== ===== ================= ===============================================  
``#address-cells``       R     ``<u32>``             指定在根节点的子节点中，``reg`` 属性中表示地址的__
                                               ``<u32>`` 单元数量。  
``#size-cells``        R     ``<u32>``             指定在根节点的子节点中，``reg`` 属性中表示大小
                                              的 ``<u32>`` 单元数量。  
``ranges``        R     ``<prop encoded   This property represents the mapping between
                             array>``              父地址到子地址空间的数量（参见 :numref:`sect-standard-properties-ranges`，
                                              范围）。  
使用说明：R=必填，O=可选，OR=可选但推荐，SD=见定义  
 ===========================================================================================

``#address-cells`` 和 ``#size-cells`` 应使用与根节点相同的值，而 ``ranges`` 应为空，以确保地址转换逻辑正常工作。

/reserved-memory/ 子节点
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

保留内存节点的每个子节点都指定了一个或多个预留内存区域。每个子节点可以使用 ``reg`` 属性来指定特定的预留内存范围，或者使用带有可选约束的 ``size`` 属性来请求动态分配的内存块。

遵循通用名称的推荐做法，节点名称应反映节点的用途（例如“*framebuffer*”或“*dma-pool*”）。如果节点是静态分配，应在名称后附加单元地址（``@<address>``）。

保留内存节点需要为静态分配使用 ``reg`` 属性，或为动态分配使用 ``size`` 属性。动态分配可以使用 ``alignment`` 和 ``alloc-ranges`` 属性来限制内存的分配位置。如果同时存在 ``reg`` 和 ``size`` 属性，则该区域将被视为静态分配，此时 ``reg`` 属性的优先级更高，而 ``size`` 将被忽略。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/reserved-memory/`` Child Node Properties

======================= ===== ========================= ===============================================
属性名称                使用值类型                    定义
======================= ===== ==================================================================
``reg``                O      ``<prop-encoded-array>`` 由任意数量的地址和大小对组成，用于指定内存范围的物理地址和大小。
``size``                O      ``<prop-encoded-array>`` 为动态分配区域预留的内存大小（以字节为单位）。此属性的大小基于父节点的``#size-cells``属性。
``alignment``           O      ``<prop-encoded-array>`` 分配时对齐的地址边界。此属性的大小基于父节点的``#size-cells``属性。
``alloc-ranges``        O      ``<prop-encoded-array>`` 指定可分配的内存区域。格式为（地址，长度对）元组，与``reg``属性相同。
``compatible``          O      ``<stringlist>``        可能包含以下字符串：

                                                           - ``shared-dma-pool``：这指的是一段内存区域，旨在作为一组设备的DMA缓冲区共享池使用。如果需要，操作系统可以使用它来实例化必要的池管理子系统。

                                                           - 供应商特定字符串格式
                                                             ``<vendor>,[<device>-]<usage>``
   ``no-map``              O      ``<empty>``              如果存在，表示操作系统不得
                                                          将该区域作为系统内存的标准映射的一部分创建虚拟映射，
                                                          也不得在除设备驱动程序控制使用该区域之外的任何情况下允许对其进行推测性访问。
   ``reusable``            O      ``<empty>``             操作系统可以使用该区域内的内存，但前提是拥有该区域的设备
                                                          驱动程序需要能够将其回收。通常这意味着操作系统可以将该区域用于存储易失性或缓存数据，
                                                          这些数据可以在其他情况下重新生成或迁移到其他地方。
   使用说明：R=必需，O=可选，OR=可选但推荐，SD=参见定义
   =======================================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

``no-map`` 和 ``reusable`` 属性是相互排斥的，同一节点中不能同时使用这两个属性。

Linux 实施说明：

- 如果存在 ``linux,cma-default``属性，则 Linux 将使用该区域作为连续内存分配器的默认池。

- 如果存在 ``linux,dma-default``属性，则 Linux 将使用该区域作为一致 DMA 分配器的默认池。

设备节点对预留内存的引用
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

在 ``/reserved-memory`` 节点中，其他设备节点可以通过向该设备节点添加 ``memory-region`` 属性来引用这些区域。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: Properties for referencing reserved-memory regions

====================== ===== ========================= ===============================================
属性名称                使用方式 值类型                  定义
====================== ===== ========================= ===============================================
``memory-region``       O     ``<prop-encoded-array>`` phandle、指定对，用于指向``/reserved-memory``的子节点
``memory-region-names`` O     ``<stringlist>>``          ``memory-region``属性中每个对应条目的名称列表
使用说明：R=必填项，O=可选项，OR=可选但推荐，SD=参见定义
 =======================================================================================================

.. _sect-reserved-memory-uefi:

``/reserved-memory`` 与 UEFI  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~  
当通过 [UEFI]_ 启动时，根据 [UEFI]_ § 7.2 的定义，在 UEFI 启动期间获取的系统内存映射中，还必须列出静态的 ``/reserved-memory`` 区域。保留的内存区域需要包含在 UEFI 内存映射中，以防止被 UEFI 应用程序分配。

具有 ``no-map`` 属性的保留区域必须在内存映射中列为 ``EfiReservedMemoryType`` 类型。所有其他保留区域必须列为 ``EfiBootServicesData`` 类型。

动态预留内存区域不得列在 [UEFI]_ 内存映射中，因为它们是在固件启动服务结束后由操作系统分配的。

``/reserved-memory`` 示例
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

此示例定义了 Linux 内核中存在的 3 个连续区域：
第一个用于所有设备驱动程序（名为 ``linux,cma``，大小为 64MiB），
第二个专用于帧缓冲设备（名为 ``framebuffer@78000000``，大小为 8MiB），
第三个用于多媒体处理（名为 ``multimedia@77000000``，大小为 64MiB）。

.. code-block:: dts

   / {
      #address-cells = <1>;
      #size-cells = <1>;

      memory {
         reg = <0x40000000 0x40000000>;
      };

reserved-memory {
         #address-cells = <1>;
         #size-cells = <1>;
         ranges;

         /* 用于连续分配的全局自动配置区域 */
         linux,cma {
            compatible = "shared-dma-pool";
            reusable;
            size = <0x4000000>;
            alignment = <0x2000>;
            linux,cma-default;
         };
        

         display_reserved: framebuffer@78000000 {
            reg = <0x78000000 0x800000>;
         };

         multimedia_reserved: multimedia@77000000 {
            compatible = "acme,multimedia-memory";
            reg = <0x77000000 0x4000000>;
         };
      };

      /* ... */

fb0: video@12300000 {  
         memory-region = <&display_reserved>;  
         /* ... */  
      };

      scaler: scaler@12500000 {
         memory-region = <&multimedia_reserved>;
         /* ... */
      };

      codec: codec@12600000 {
         memory-region = <&multimedia_reserved>;
         /* ... */
      };
   };

``/chosen`` 节点
----------------

``/chosen`` 节点并不代表系统中的实际设备，而是描述了系统固件在运行时选择的或指定的参数。它必须是根节点的子节点。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/chosen`` Node Properties

属性名称              使用值类型                        定义
====================== ===== ===================== ===============================================
``bootargs``            O     ``<string>``          指定客户端程序启动参数的字符串。如果不需要启动参数，该值可能为空字符串。
``bootsource``          O     ``<string>``          指定用于加载初始启动程序的设备的完整路径的字符串。
如果初始启动程序分为多个阶段，此路径表示 BootROM 加载第一个阶段的存储介质或设备（例如 fastboot 使用的设备）。
该设备可能与后续阶段加载启动程序或客户端程序的设备不同，因为此属性并非用于表示这些设备。
启动程序的后期阶段或客户端程序可能会使用此信息，以便根据此属性优先选择该设备来加载后续阶段，或者知道存储介质以闪存更新。
``stdout-path``         O     ``<string>``          指定用于启动控制台输出的设备的完整路径的字符串。如果值中包含字符：“:”，则表示路径的结束。
该值可以是别名。
如果没有指定 stdin-path 属性，则应假设 stdout-path 定义了输入设备。
``stdin-path``          O     ``<string>``          指定用于启动控制台输入的设备的完整路径的字符串。
如果值中包含字符：“:”，则表示路径的结束。
该值可以是别名。
使用说明：R=必需，O=可选，OR=可选但推荐，SD=参见定义
 ===================================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

**示例**

.. code-block:: dts

    chosen {
        bootargs = "root=/dev/nfs rw nfsroot=192.168.1.1 console=ttyS0,115200";
    };

可能会遇到包含已弃用的 *stdout-path* 属性的旧版本 devicetree，该属性名为 *linux,stdout-path*。为了兼容性，如果不存在 *stdout-path* 属性，客户端程序可能需要支持 *linux,stdout-path*。这两个属性的含义和用法是相同的。

``/cpus`` 节点属性
-------------------------

所有设备树都需要一个 ``/cpus`` 节点。它并不代表系统中的实际设备，而是作为子 ``cpu`` 节点的容器，这些子节点表示系统的 CPU。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/cpus`` Node Properties

====================== ===== ===================== ===============================================
属性名称                使用值类型                    定义
====================== ===== ===================== ===============================================
``#address-cells``      R     ``<u32>``            该值指定了``reg``属性数组中的每个元素
                                                      作为其子节点所包含的单元格数量。
``#size-cells``         R     ``<u32>``            值为0。表示此节点的子节点中不需要设置``reg``属性中的尺寸。
使用说明：R=必需，O=可选，OR=可选但推荐，SD=参见定义
 ===================================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

``/cpus`` 节点可能包含在 ``cpu`` 节点中常见的属性。详情请参阅 :numref:`sect-cpus-cpu-node-properties`。

示例请参见 :numref:`sect-cpu-node-example`。

.. _sect-cpus-cpu-node-properties:

``/cpus/cpu*`` 节点属性
------------------------------

一个 ``cpu`` 节点代表一个硬件执行模块，该模块具有足够的独立性，能够运行操作系统而不干扰可能运行其他操作系统的其他 CPU。

共享 MMU 的硬件线程通常会被归类在一个 ``cpu`` 节点下。如果设计的是更复杂的 CPU 架构，则 CPU 的绑定必须描述该架构（例如不共享 MMU 的线程）。

CPU和线程使用统一的编号体系进行标识，该体系应尽可能与中断控制器的CPU/线程编号保持一致。

在 ``cpu`` 节点中具有相同值的属性可以放在 ``/cpus`` 节点中。客户端程序必须首先检查特定的 ``cpu`` 节点，但如果找不到预期的属性，则应该查看父级 ``/cpus`` 节点。这样就能更简洁地表示所有 CPU 上相同的属性。

每个 CPU 节点的节点名称应为 ``cpu``。

``/cpus/cpu*`` 节点的一般特性  
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

下表描述了 ``cpu`` 节点的一般属性。在 :numref:`table-cpu-node-props` 中描述的一些属性是选定的标准属性，但包含具体的适用细节。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. _table-cpu-node-props:
.. table:: ``/cpus/cpu*`` Node General Properties
   :class: 长表

====================== ===== ================== ===============================================  
属性名称                使用值类型                 定义  
====================== ===== ================== ===============================================  
``device_type``        | R   | ``<string>``     值应为 ``"cpu"``。  
``reg``                R    数组               *reg* 的值是一个 ``<prop-encoded-array>``，  
                                                  用于定义由 CPU 节点表示的 CPU/线程的唯一 ID。

如果 CPU 支持多个线程（即多个执行流），则 *reg* 属性是一个数组，每个线程对应一个元素。``/cpus`` 节点上的 *#address-cells* 指定了数组中每个元素占用的单元格数。软件可以通过将 *reg* 的大小除以父节点的 *#address-cells* 来确定线程的数量。

如果某个 CPU/线程可能是外部中断的目标，那么*reg*属性值必须是一个唯一的 CPU/线程 ID，该 ID 能够被中断控制器寻址。

如果某个 CPU/线程不是外部中断的目标，那么该地址必须唯一，并且不得超出中断控制器所处理的地址范围。

如果 CPU/线程的 PIR（待处理中断寄存器）可修改，客户端程序应修改 PIR 以匹配 *reg* 属性值。如果 PIR 无法修改且 PIR 值与中断控制器编号空间不同，则 CPU 绑定机制可根据需要定义特定于绑定的 PIR 值表示方式。
``clock-frequency`` | O   | 数组 指定了 CPU 的时钟频率（以赫兹为单位），如果该值是恒定的。该值有两种形式之一：
``<prop-encoded-array>``

                                                   * A 是一个 32 位整数，由一个 ``<u32>`` 组成，
用于指定频率。
                                                   * A 是一个 64 位整数，表示为 ``<u64>``，
用于指定频率。

``timebase-frequency`` | O   | array 指定了时间基准和递减寄存器更新的当前频率（以赫兹为单位）。该值采用两种形式之一表示：<prop-encoded-array>。

                                                   * A 是一个 32 位整数，由一个 ``<u32>`` 组成，
用于指定频率。
                                                   * A 则表示为一个 ``<u64>`` 的 64 位整数。

``status``             SD    ``<string>``       描述CPU状态的标准属性。此属性应存在于表示对称多处理（SMP）配置中CPU的节点上。对于CPU节点，``"okay"``、``"disabled"`` 和 ``"fail"`` 值的含义如下：

``"okay"``：
    中央处理器正在运行。

``"disabled"``：
    当前 CPU 处于静止状态。

``"fail"``：
    中央处理器无法运行或不存在。

静止的 CPU 处于一种状态，在这种状态下它既不能干扰其他 CPU 的正常运行，其状态也不会受到其他正在运行的 CPU 正常运行的影响，除非通过显式的方法启用或重新启用静止 CPU（请参阅 enable-method 属性）。

特别地，运行中的 CPU 应能够发出广播式的 TLB 无效化操作，而不影响静止的 CPU。

示例：静止的 CPU 可能处于自旋循环状态、被重置状态，或与系统总线电气隔离，或者处于其他依赖于实现的特定状态。

具有 ``"fail"`` 状态的 CPU 不会以任何方式影响系统。此状态被分配给那些没有相应 CPU 的节点。  
``enable-method``      | SD  | ``<stringlist>`` 描述了如何启用处于禁用状态的 CPU。对于具有 ``"disabled"`` 值的 CPU，此属性是必需的。该值由一个或多个字符串组成，用于定义释放此 CPU 的方法。如果客户端程序识别到任何这些方法，它可以使用它们。该值应为以下之一：

``"spin-table"``：
    采用 |spec| 中定义的旋转表方法启用了 CPU。

``"[vendor],[method]"``：  
描述CPU从``"disabled"``状态释放的方法的实现相关字符串。所需格式为：``"[vendor],[method]"``，其中供应商是表示制造商名称的字符串，方法则是表示特定于供应商的机制的字符串。

示例：``"fsl,MPC8572DS"``

.. note:: Other methods may be added to later
|spec| 规范的修订版本。
``cpu-release-addr`` | SD  | ``<u64>`` 对于具有 enable-method 属性的 CPU 节点，需要 cpu-release-addr 属性。该值指定了释放次级 CPU 使其脱离旋转循环的物理地址。
使用说明：R=必需，O=可选，OR=可选但推荐，SD=参见定义
 ===============================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/cpus/cpu*`` Node Power ISA Properties
   :class: longtable

============================ ===== ============== ===============================================  
属性名称                       使用值类型                定义  
============================ ===== ============== ===============================================  
``power-isa-version``        | O   | ``<string>`` 一个字符串，用于指定 Power ISA 版本字符串中的数值部分。例如，对于遵循 Power ISA 版本 2.06 的实现，此属性的值应为 ``"2.06"``。  
``power-isa-*``              | O   | ``<empty>`` 如果存在 ``power-isa-version`` 属性，则对于 Power ISA 版本第一卷“类别”部分中的每个类别，都会存在一个名为 ``power-isa-[CAT]`` 的属性。其中，将所有大写字母转换为小写的 ``[CAT]`` 是缩略的类别名称，表示该类别被实现支持。

例如，如果 power-isa-version 属性存在且其值为 ``"2.06"``，并且 power-isa-e.hv 属性也存在，那么实现支持 Power ISA 版本 2.06 中定义的 [Category:Embedded.Hypervisor]。
``cache-op-block-size``      | SD  | ``<u32>`` 指定了缓存块指令操作的字节块大小（例如 dcbz）。如果与 L1 缓存块大小不同，则需要此参数。
``reservation-granule-size`` | SD  | ``<u32>`` 指定了该处理器支持的保留粒度大小，单位为字节。
``mmu-type``                 O     ``<string>`` 指定了 CPU 的 MMU 类型。

有效值如下所示：

                                                     * ``"mpc8xx"``
                                                     * ``"ppc40x"``
                                                     * ``"ppc440"``
                                                     * ``"ppc476"``
                                                     * ``"power-embedded"``
                                                     * ``"powerpc-classic"``
                                                     * ``"power-server-stab"``
                                                     * ``"power-server-slb"``
                                                     * __RST_PLH_0267%
   使用说明：R=必填，O=可选，OR=可选但推荐，SD=详见定义
   =================================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

在旧版本的 devicetree 中，可能会发现 CPU 节点包含 bus-frequency 属性。为了兼容性，客户端程序可能需要支持 bus-frequency。该值的格式与 clock-frequency 相同。建议的做法是使用 clock-frequency 属性来表示总线节点的频率。

TLB 属性
~~~~~~~~~~~~~~

以下 CPU 节点的属性描述了处理器 MMU 中的翻译侧缓冲区。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/cpu/cpu*`` Node Power ISA TLB Properties

============= ===== =========== ===============================================
属性名称 使用 值 类型 定义
============= ===== =========== ===============================================
``tlb-split`` SD ``<empty>`` 如果存在，表示TLB采用分离配置，即指令和数据分别有独立的TLB。如果不存在，则表示TLB采用统一配置。对于采用分离配置的CPU，此属性是必需的。
``tlb-size`` SD ``<u32>`` 指定TLB中的条目数量。对于采用统一指令和数据地址TLB的CPU，此属性是必需的。
``tlb-sets`` SD ``<u32>`` 指定TLB中的关联集数量。对于采用统一指令和数据地址TLB的CPU，此属性是必需的。
``d-tlb-size`` SD ``<u32>`` 指定数据TLB中的条目数量。对于采用分离配置TLB的CPU，此属性是必需的。
``d-tlb-sets`` SD ``<u32>`` 指定数据TLB中的关联集数量。对于采用分离配置TLB的CPU，此属性是必需的。
``i-tlb-size`` SD ``<u32>`` 指定指令TLB中的条目数量。对于采用分离配置TLB的CPU，此属性是必需的。
``i-tlb-sets`` SD ``<u32>`` 指定指令TLB中的关联集数量。对于采用分离配置TLB的CPU，此属性是必需的。
使用说明：R=必需，O=可选，OR=可选但推荐，SD=见定义
 ================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但为可选。

内部（L1）缓存属性
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

以下 CPU 节点的属性描述了处理器的内部 L1 缓存。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/cpu/cpu*`` Node Power ISA Cache Properties

属性名称              使用值 类型            定义
====================== ===== ============= ===============================================
``cache-unified``       SD    ``<empty>`` 如果存在，表示缓存具有统一的组织结构。如果不存在，则表示缓存采用哈佛架构，指令缓存和数据缓存分开。
``cache-size``          SD    ``<u32>``     指定统一缓存的字节大小。如果缓存是统一的（合并了指令和数据），则此为必填项。
``cache-sets``          SD    ``<u32>``     指定统一缓存中的关联集数量。如果缓存是统一的（合并了指令和数据），则此为必填项。
``cache-block-size``    SD    ``<u32>``     指定统一缓存的字节块大小。如果处理器具有统一的缓存（合并了指令和数据），则此为必填项。
``cache-line-size``     SD    ``<u32>``     指定统一缓存的字节行大小，如果与缓存块大小不同。如果处理器具有统一的缓存（合并了指令和数据），则此为必填项。
``i-cache-size``        SD    ``<u32>``     指定指令缓存的字节大小。如果CPU有独立的指令缓存，则此为必填项。
``i-cache-sets``        SD    ``<u32>``     指定指令缓存中的关联集数量。如果CPU有独立的指令缓存，则此为必填项。
``i-cache-block-size``  SD    ``<u32>``     指定指令缓存的字节块大小。如果CPU有独立的指令缓存，则此为必填项。
``i-cache-line-size``   SD    ``<u32>``     指定指令缓存的字节行大小，如果与缓存块大小不同。如果CPU有独立的指令缓存，则此为必填项。
``d-cache-size``        SD    ``<u32>``     指定数据缓存的字节大小。如果CPU有独立的数据缓存，则此为必填项。
``d-cache-sets``        SD    ``<u32>``     指定数据缓存中的关联集数量。如果CPU有独立的数据缓存，则此为必填项。
``d-cache-block-size``  SD    ``<u32>``     指定数据缓存的字节块大小。如果CPU有独立的数据缓存，则此为必填项。
``d-cache-line-size``   SD    ``<u32>``     指定数据缓存的字节行大小，如果与缓存块大小不同。如果CPU有独立的数据缓存，则此为必填项。
``next-level-cache``    SD    ``<phandle>`` 如果存在，表示存在另一层缓存。该值为下一层缓存的phandle。phandle值的类型在:numref:`sect-standard-properties-phandle`中有详细说明。
使用说明：R=必填，O=可选，OR=可选但推荐，SD=参见定义
 ===========================================================================================

.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但为可选。

可能会遇到包含名为 ``l2-cache`` 的过时版本的下一级缓存属性的 devicetree。为了兼容性，如果不存在下一级缓存属性，客户端程序可能需要支持 __RST_PLH_0311%。这两个属性的含义和使用是相同的。

.. _sect-cpu-node-example:

示例
~~~~~~~

这是一个具有一个子 CPU 节点的 ``/cpus`` 节点的示例：

.. code-block:: dts

    cpus {
        #address-cells = <1>;
        #size-cells = <0>;
        cpu@0 {
            device_type = "cpu";
            reg = <0>;
            d-cache-block-size = <32>; // L1 - 32 字节
            i-cache-block-size = <32>; // L1 - 32 字节
            d-cache-size = <0x8000>; // L1, 32K
            i-cache-size = <0x8000>; // L1, 32K
            timebase-frequency = <82500000>; // 82.5 MHz
            clock_frequency = <825000000>; // 825 MHz
        };
    };

多级共享缓存节点 (``/cpus/cpu*/l?-cache``)
------------------------------------------------------------

处理器和系统可以实现更多级别的缓存层次结构。例如，二级（L2）或三级（L3）缓存。这些缓存可能紧密集成到CPU中，也可能在多个CPU之间共享。

值为 ``"cache"`` 的设备节点描述了以下类型的缓存。

缓存节点应定义 phandle 属性，所有与该缓存关联或共享该缓存的 CPU 节点或缓存节点都应包含指定该缓存节点的 phandle 的下一级缓存属性。

缓存节点可以表示在设备树中的某个 CPU 节点或其他适当位置。

多层共享缓存通过表3-9中的属性表示。L1缓存的属性在表3-8中描述。

.. tabularcolumns:: | p{4cm} p{0.75cm} p{4cm} p{6.5cm} |
.. table:: ``/cpu/cpu*/l?-cache`` Node Power ISA Multiple-level and Shared Cache Properties

============== ===== ============ ===============================================
属性名称          使用值类型          定义
============== ===== =========================================================================
``compatible``  R     ``<string>`` 标准属性。其值应包含字符串``"cache"``。
``cache-level``  R     ``<u32>``   指定缓存层次结构中的级别。例如，二级缓存的值为2。
使用说明：R=必填项，O=可选项，OR=可选但推荐，SD=参见定义
 ==================================================================================


.. note:: All other standard properties
   (:numref:`sect-standard-properties`) 是允许的，但属于可选内容。

示例
~~~~~~~

请参考以下两个 CPU 的设备树表示示例，每个 CPU 都拥有自己的片上 L2 缓存和共享的 L3 缓存。

.. code-block:: dts

    cpus {
        #address-cells = <1>;
        #size-cells = <0>;
        cpu@0 {
            device_type = "cpu";
            reg = <0>;
            cache-unified;
            cache-size = <0x8000>; // L1, 32 KB
            cache-block-size = <32>;
            timebase-frequency = <82500000>; // 82.5 MHz
            next-level-cache = <&L2_0>; // phandle to L2

L2_0:l2-cache {
                compatible = "cache";
                cache-unified;
                cache-size = <0x40000>; // 256 KB

cache-sets = <1024>;
cache-block-size = <32>;
cache-level = <2>;
next-level-cache = <&L3>; // 从 phandle 到 L3

L3:l3-cache {
                    compatible = "cache";
                    cache-unified;
                    cache-size = <0x40000>; // 256 KB
                    cache-sets = <0x400>; // 1024
                    cache-block-size = <32>;
                    cache-level = <3>;
                };
            };
        };

        cpu@1 {
            device_type = "cpu";
            reg = <1>;
            cache-unified;
            cache-block-size = <32>;
            cache-size = <0x8000>; // L1, 32 KB
            timebase-frequency = <82500000>; // 82.5 MHz
            clock-frequency = <825000000>; // 825 MHz
            next-level-cache = <&L2_1>; // phandle to L2
            L2_1:l2-cache {
                compatible = "cache";
                cache-unified;
                cache-level = <2>;
                cache-size = <0x40000>; // 256 KB
                cache-sets = <0x400>; // 1024
                cache-line-size = <32>; // 32 bytes
                next-level-cache = <&L3>; // phandle to L3
            };
        };
    };