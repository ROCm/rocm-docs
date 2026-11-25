.. meta::
  :description: Supported data types of AMD GPUs and libraries in ROCm.
  :keywords: precision, data types, HIP types, int8, float8, float8 (E4M3),
             float8 (E5M2), bfloat8, float16, half, bfloat16, tensorfloat32,
             float, float32, float64, double, AMD data types, HIP data types,
             ROCm precision, ROCm data types, fixed-point emulation,
             Ozaki Scheme II, float64 emulation, float32 emulation

*************************************************************
Data types and precision support
*************************************************************

This topic summarizes the data types supported on AMD GPUs and
ROCm libraries, along with corresponding :doc:`HIP <hip:index>` data types.

Integral types
==============

The signed and unsigned integral types supported by ROCm are listed in
the following table.

.. list-table::
    :header-rows: 1
    :widths: 15,35,50

    *
      - Type name
      - HIP type
      - Description
    *
      - int8
      - ``int8_t``, ``uint8_t``
      - A signed or unsigned 8-bit integer
    *
      - int16
      - ``int16_t``, ``uint16_t``
      - A signed or unsigned 16-bit integer
    *
      - int32
      - ``int32_t``, ``uint32_t``
      - A signed or unsigned 32-bit integer
    *
      - int64
      - ``int64_t``, ``uint64_t``
      - A signed or unsigned 64-bit integer

.. _precision_support_floating_point_types:

Floating-point types
====================

The floating-point types supported by ROCm are listed in the following table.

.. image:: ./images/floating-point-data-types.png
    :alt: Supported floating-point types

.. list-table::
    :header-rows: 1
    :widths: 15,25,60

    *
      - Type name
      - HIP type
      - Description

    *
      - float4 (E2M1)
      - | ``__hip_fp4_e2m1``
      - A 4-bit floating-point number with **E2M1** bit layout, as described
        in :doc:`low precision floating point types page <hip:reference/low_fp_types>`.

    *
      - float6 (E3M2)
      - | ``__hip_fp6_e3m2``
      - A 6-bit floating-point number with **E3M2** bit layout, as described
        in :doc:`low precision floating point types page <hip:reference/low_fp_types>`.

    *
      - float6 (E2M3)
      - | ``__hip_fp6_e2m3``
      - A 6-bit floating-point number with **E2M3** bit layout, as described
        in :doc:`low precision floating point types page <hip:reference/low_fp_types>`.

    *
      - float8 (E4M3)
      - | ``__hip_fp8_e4m3_fnuz``,
        | ``__hip_fp8_e4m3``
      - An 8-bit floating-point number with **E4M3** bit layout, as described in :doc:`low precision floating point types page <hip:reference/low_fp_types>`.
        The FNUZ variant has expanded range with no infinity or signed zero (NaN represented as negative zero),
        while the OCP variant follows the Open Compute Project specification.

    *
      - float8 (E5M2)
      - | ``__hip_fp8_e5m2_fnuz``,
        | ``__hip_fp8_e5m2``
      - An 8-bit floating-point number with **E5M2** bit layout, as described in :doc:`low precision floating point types page <hip:reference/low_fp_types>`.
        The FNUZ variant has expanded range with no infinity or signed zero (NaN represented as negative zero),
        while the OCP variant follows the Open Compute Project specification.

    *
      - float16
      - ``half``
      - A 16-bit floating-point number that conforms to the IEEE 754-2008
        half-precision storage format.

    *
      - bfloat16
      - ``bfloat16``
      - A shortened 16-bit version of the IEEE 754 single-precision storage
        format.

    *
      - tensorfloat32
      - Not available
      - A floating-point number that occupies 32 bits or less of storage,
        providing improved range compared to half (16-bit) format, at
        (potentially) greater throughput than single-precision (32-bit) formats.

    *
      - float32
      - ``float``
      - A 32-bit floating-point number that conforms to the IEEE 754
        single-precision storage format.

    *
      - float64
      - ``double``
      - A 64-bit floating-point number that conforms to the IEEE 754
        double-precision storage format.

.. note::

  * The float8 and tensorfloat32 types are internal types used in calculations
    in Matrix Cores and can be stored in any type of the same size.

  * CDNA3 natively supports FP8 FNUZ (E4M3 and E5M2), which differs from the customized
    FP8 format used with NVIDIA H100
    (`FP8 Formats for Deep Learning <https://arxiv.org/abs/2209.05433>`_).

  * In some AMD documents and articles, float8 (E5M2) is referred to as bfloat8.

  * The :doc:`low precision floating point types page <hip:reference/low_fp_types>`
    describes how to use these types in HIP with examples.

Level of support definitions
============================

In the following sections, icons represent the level of support. These icons,
described in the following table, are also used in the library data type support
pages.

.. list-table::
    :header-rows: 1

    *
      - Icon
      - Definition

    *
      - NA
      - Not applicable

    *
      - ❌
      - Not supported

    *
      - ⚠️
      - Partial support

    *
      - ✅
      - Full support

.. note::

  * Full support means that the type is supported natively or with hardware
    emulation.

  * Native support means that the operations for that type are implemented in
    hardware. Types that are not natively supported are emulated with the
    available hardware. The performance of non-natively supported types can
    differ from the full instruction throughput rate. For example, 16-bit
    integer operations can be performed on the 32-bit integer ALUs at full rate;
    however, 64-bit integer operations might need several instructions on the
    32-bit integer ALUs.

  * Any type can be emulated by software, but this page does not cover such
    cases.

Data type support by hardware architecture
==========================================

AMD's GPU lineup spans multiple architecture generations:

* CDNA1 such as MI100
* CDNA2 such as MI210, MI250, and MI250X
* CDNA3 such as MI300A, MI300X, and MI325X
* CDNA4 such as MI350X and MI355X
* RDNA2 such as PRO W6800 and PRO V620
* RDNA3 such as RX 7900XT and RX 7900XTX
* RDNA4 such as RX 9070 and RX 9070XT

HIP C++ type implementation support
-----------------------------------

The HIP C++ types available on different hardware platforms are listed in the
following table.

.. list-table::
    :header-rows: 1

    *
      - HIP C++ Type
      - CDNA1
      - CDNA2
      - CDNA3
      - CDNA4
      - RDNA2
      - RDNA3
      - RDNA4

    *
      - ``int8_t``, ``uint8_t``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``int16_t``, ``uint16_t``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``int32_t``, ``uint32_t``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``int64_t``, ``uint64_t``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``__hip_fp4_e2m1``
      - ❌
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ❌

    *
      - ``__hip_fp6_e2m3``
      - ❌
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ❌

    *
      - ``__hip_fp6_e3m2``
      - ❌
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ❌

    *
      - ``__hip_fp8_e4m3_fnuz``
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ❌
      - ❌

    *
      - ``__hip_fp8_e5m2_fnuz``
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ❌
      - ❌

    *
      - ``__hip_fp8_e4m3``
      - ❌
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ✅

    *
      - ``__hip_fp8_e5m2``
      - ❌
      - ❌
      - ❌
      - ✅
      - ❌
      - ❌
      - ✅

    *
      - ``half``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``bfloat16``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``float``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

    *
      - ``double``
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅
      - ✅

.. note::

  Library support for specific data types is contingent upon hardware support.
  Even if a ROCm library indicates support for a particular data type, that type
  will only be fully functional if the underlying hardware architecture (as shown
  in the table above) also supports it. For example, fp8 types are only available
  on architectures shown with a checkmark in the relevant rows.

Compute units support
---------------------

The following table lists data type support for compute units.

.. tab-set::

  .. tab-item:: Integral types
    :sync: integral-type

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - int8
        - int16
        - int32
        - int64

      *
        - CDNA1
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - CDNA2
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - CDNA3
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - CDNA4
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - RDNA2
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - RDNA3
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - RDNA4
        - ✅
        - ✅
        - ✅
        - ✅

  .. tab-item:: Low precision floating-point types
    :sync: floating-point-type-low

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - float4
        - float6 (E2M3)
        - float6 (E3M2)
        - float8 (E4M3)
        - float8 (E5M2)

      *
        - CDNA1
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA2
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA3
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA4
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA2
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA3
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA4
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

  .. tab-item:: High precision floating-point types
    :sync: floating-point-type-high

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - float16
        - bfloat16
        - tensorfloat32
        - float32
        - float64

      *
        - CDNA1
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - CDNA2
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - CDNA3
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - CDNA4
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - RDNA2
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - RDNA3
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - RDNA4
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

Matrix core support
-------------------

The following table lists data type support for AMD GPU matrix cores.

.. tab-set::

  .. tab-item:: Integral types
    :sync: integral-type

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - int8
        - int16
        - int32
        - int64

      *
        - CDNA1
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - CDNA2
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - CDNA3
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - CDNA4
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - RDNA2
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - RDNA3
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - RDNA4
        - ✅
        - ❌
        - ❌
        - ❌

  .. tab-item:: Low precision floating-point types
    :sync: floating-point-type-low

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - float4
        - float6 (E2M3)
        - float6 (E3M2)
        - float8 (E4M3)
        - float8 (E5M2)

      *
        - CDNA1
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA2
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA3
        - ❌
        - ❌
        - ❌
        - ✅
        - ✅

      *
        - CDNA4
        - ✅
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - RDNA2
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA3
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA4
        - ❌
        - ❌
        - ❌
        - ✅
        - ✅

  .. tab-item:: High precision floating-point types
    :sync: floating-point-type-high

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - float16
        - bfloat16
        - tensorfloat32
        - float32
        - float64

      *
        - CDNA1
        - ✅
        - ✅
        - ❌
        - ✅
        - ❌

      *
        - CDNA2
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - CDNA3
        - ✅
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - CDNA4
        - ✅
        - ✅
        - ✅
        - ✅
        - ✅

      *
        - RDNA2
        - ✅
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - RDNA3
        - ✅
        - ✅
        - ❌
        - ❌
        - ❌

      *
        - RDNA4
        - ✅
        - ✅
        - ❌
        - ❌
        - ❌

Atomic operations support
-------------------------

The following table lists which data types are supported for atomic
operations on AMD GPUs. The atomics operation type behavior is affected by the
memory locations, memory granularity, or scope of operations. For detailed
various support of atomic read-modify-write (atomicRMW) operations collected on
the :ref:`Hardware atomics operation support <hw_atomics_operation_support>`
page.

.. tab-set::

  .. tab-item:: Integral types
    :sync: integral-type

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - int8
        - int16
        - int32
        - int64
      *
        - CDNA 1
        - ❌
        - ❌
        - ✅
        - ✅
      *
        - CDNA 2
        - ❌
        - ❌
        - ✅
        - ✅
      *
        - CDNA 3
        - ❌
        - ❌
        - ✅
        - ✅

      *
        - RDNA 3
        - ❌
        - ❌
        - ✅
        - ✅

      *
        - RDNA 4
        - ❌
        - ❌
        - ✅
        - ✅

  .. tab-item:: Low precision floating-point types
    :sync: floating-point-type-low

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - float4
        - float6 (E2M3)
        - float6 (E3M2)
        - float8 (E4M3)
        - float8 (E5M2)

      *
        - CDNA 1
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA 2
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA 3
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - CDNA 4
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA 2
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA 3
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

      *
        - RDNA 4
        - ❌
        - ❌
        - ❌
        - ❌
        - ❌

  .. tab-item:: High precision floating-point types
    :sync: floating-point-type-high

    .. list-table::
      :header-rows: 1

      *
        - Type name
        - 2 x float16
        - 2 x bfloat16
        - tensorfloat32
        - float32
        - float64

      *
        - CDNA 1
        - ✅
        - ✅
        - ❌
        - ✅
        - ❌

      *
        - CDNA 2
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - CDNA 3
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - CDNA 4
        - ✅
        - ✅
        - ❌
        - ✅
        - ✅

      *
        - RDNA 2
        - ❌
        - ❌
        - ❌
        - ✅
        - ❌

      *
        - RDNA 3
        - ❌
        - ❌
        - ❌
        - ✅
        - ❌

      *
        - RDNA 4
        - ✅
        - ✅
        - ❌
        - ✅
        - ❌

.. note::

   You can emulate atomic operations using software for cases that are not
   natively supported. Software-emulated atomic operations have a high negative
   performance impact when they frequently access the same memory address.

Data type support in ROCm libraries
===================================

ROCm library support for int8, float8 (E4M3), float8 (E5M2), int16, float16,
bfloat16, int32, tensorfloat32, float32, int64, and float64 is listed in the
following tables.

Libraries input/output type support
-----------------------------------

The following tables list ROCm library support for specific input and output
data types. Select a library from the below table to view the supported data
types.

.. datatemplate:yaml:: /data/reference/precision-support/precision-support.yaml

    {% set library_groups = data.library_groups %}

    .. raw:: html

        <div id="vllm-benchmark-ud-params-picker" class="container-fluid">
            <div class="row">
                <div class="col-2 me-2 model-param-head">Category</div>
                <div class="row col-10">
    {% for group in library_groups %}
                    <div class="col-6 model-param" data-param-k="model-group" data-param-v="{{ group.tag }}" tabindex="0">{{ group.group }}</div>
    {% endfor %}
                </div>
            </div>

            <div class="row mt-1">
                <div class="col-2 me-2 model-param-head">Library</div>
                <div class="row col-10">
    {% for group in library_groups %}
        {% for library in group.libraries %}
                    <div class="col-6 model-param" data-param-k="model" data-param-v="{{ library.tag }}" data-param-group="{{ group.tag }}" tabindex="0">{{ library.name }}</div>
        {% endfor %}
    {% endfor %}
                </div>
            </div>
        </div>

    {% for group in library_groups %}
        {% for library in group.libraries %}

    .. container:: model-doc {{ library.tag }}

        For more information, please visit :doc:`{{ library.name }} <{{ library.doc_link }}>`.

        .. list-table::
            :header-rows: 1
            :widths: 70, 30

            *
                - Data Type
                - Support
    {% for data_type in library.data_types %}
            *
                - {{ data_type.type }}
                - {{ data_type.support }}
    {% endfor %}

        {% endfor %}
    {% endfor %}

.. note::

  The meaning of partial support depends on the library. Please refer to the individual
  libraries' documentation for more information.

.. note::

  As random number generation libraries, rocRAND and hipRAND only specify output
  data types for the random values they generate, with no need for input data
  types.

.. note::

  hipBLASLt supports additional data types as internal compute types, which may
  differ from the supported input/output types shown in the tables above. While
  TensorFloat32 is not supported as an input or output type in this library, it
  is available as an internal compute type. For complete details on supported
  compute types, refer to the :doc:`hipBLASLt <hipblaslt:reference/data-type-support>`
  documentation.

hipDataType enumeration
-----------------------

The ``hipDataType`` enumeration defines data precision types and is primarily
used when the data reference itself does not include type information, such as
in ``void*`` pointers. This enumeration is mainly utilized in BLAS libraries.
The HIP type equivalents of the ``hipDataType`` enumeration are listed in the
following table with descriptions and values.

.. list-table::
    :header-rows: 1
    :widths: 25,25,10,40

    *
      - hipDataType
      - HIP type
      - Value
      - Description

    *
      - ``HIP_R_8I``
      - ``int8_t``
      - 3
      - 8-bit real signed integer.

    *
      - ``HIP_R_8U``
      - ``uint8_t``
      - 8
      - 8-bit real unsigned integer.

    *
      - ``HIP_R_16I``
      - ``int16_t``
      - 20
      - 16-bit real signed integer.

    *
      - ``HIP_R_16U``
      - ``uint16_t``
      - 22
      - 16-bit real unsigned integer.

    *
      - ``HIP_R_32I``
      - ``int32_t``
      - 10
      - 32-bit real signed integer.

    *
      - ``HIP_R_32U``
      - ``uint32_t``
      - 12
      - 32-bit real unsigned integer.

    *
      - ``HIP_R_32F``
      - ``float``
      - 0
      - 32-bit real single precision floating-point.

    *
      - ``HIP_R_64F``
      - ``double``
      - 1
      - 64-bit real double precision floating-point.

    *
      - ``HIP_R_16F``
      - ``half``
      - 2
      - 16-bit real half precision floating-point.

    *
      - ``HIP_R_16BF``
      - ``bfloat16``
      - 14
      - 16-bit real bfloat16 precision floating-point.

    *
      - ``HIP_R_8F_E4M3``
      - ``__hip_fp8_e4m3``
      - 28
      - 8-bit real float8 precision floating-point (OCP version).

    *
      - ``HIP_R_8F_E5M2``
      - ``__hip_fp8_e5m2``
      - 29
      - 8-bit real bfloat8 precision floating-point (OCP version).

    *
      - ``HIP_R_6F_E2M3``
      - ``__hip_fp6_e2m3``
      - 31
      - 6-bit real float6 precision floating-point.

    *
      - ``HIP_R_6F_E3M2``
      - ``__hip_fp6_e3m2``
      - 32
      - 6-bit real bfloat6 precision floating-point.

    *
      - ``HIP_R_4F_E2M1``
      - ``__hip_fp4_e2m1``
      - 33
      - 4-bit real float4 precision floating-point.

    *
      - ``HIP_R_8F_E4M3_FNUZ``
      - ``__hip_fp8_e4m3_fnuz``
      - 1000
      - 8-bit real float8 precision floating-point (FNUZ version).

    *
      - ``HIP_R_8F_E5M2_FNUZ``
      - ``__hip_fp8_e5m2_fnuz``
      - 1001
      - 8-bit real bfloat8 precision floating-point (FNUZ version).

The full list of the ``hipDataType`` enumeration listed in `library_types.h <https://github.com/ROCm/hip/blob/amd-staging/include/hip/library_types.h>`_.

.. _precision_support_fixed_point_emulation:

Fixed-point emulation for float32 and float64 matrix multiplication
===================================================================

ROCm can emulate float64 and float32 matrix multiplication on
low-precision matrix cores using the **Ozaki scheme**, a decomposition that
recovers a high-precision matrix product from repeated low-precision matrix
operations.

Emulation is a throughput optimization rather than a way to use a type the
hardware doesn't support. It helps where the low-precision peak throughput
greatly exceeds float64 or float32 peak throughput, so that running several
low-precision passes still costs less than one native pass. Because the
emulated operation is a matrix multiplication, the technique applies to any
routine built on GEMM, not only to GEMM itself.

The scheme doesn't depend on which low-precision format carries it. Any matrix
instruction that multiplies its inputs and accumulates them without rounding
can serve as the substrate, which in practice means int8 accumulating into
int32, or float8 accumulating into float32. The substrate sets how many passes a
given accuracy target costs, so which one wins depends on the relative
throughput of each format on a given architecture. For a comparison, see
:ref:`precision_support_emulation_substrate`.

Hardware trends
---------------

Across accelerator generations, low-precision matrix throughput has grown faster
than native float64 and float32 throughput. Emulation converts that surplus
into effective high-precision throughput.

The following table compares theoretical peak throughput from published
specifications. The two emulated columns are derived rather than measured: they
divide int8 peak throughput by an estimated number of int8 passes for Ozaki II,
15 for a float64 target and 8 for a float32 target. The float64 count is the
upper end of the range in the Ozaki II paper's experiments. The actual count
depends on the input (see :ref:`precision_support_emulation_precision`). The
figure in parentheses compares the emulated result against the same device's
native throughput for that type.

.. list-table::
    :header-rows: 1
    :widths: 16,15,15,15,20,19

    *
      - Device
      - float64 TFLOP/s
      - float32 TFLOP/s
      - int8 TOP/s
      - Emulated float64 TFLOP/s
      - Emulated float32 TFLOP/s

    *
      - MI300X
      - 163
      - 163
      - 2600
      - 173 (1.1x)
      - 325 (2.0x)

    *
      - MI350X
      - 72.1
      - 144
      - 4600
      - 307 (4.3x)
      - 575 (4.0x)

    *
      - MI355X
      - 78.6
      - 157
      - 5000
      - 333 (4.2x)
      - 625 (4.0x)

These are ceilings, not expected speedups. They ignore the bandwidth-bound
scaling, extraction, and reconstruction work around the int8 passes, so only
large GEMMs with high arithmetic intensity approach them. On a device
where the ratio is near or below 1.0x, such as MI300X for float64, emulation has
nothing to offer and the native path is the better choice.

This is why emulation defaults to a performance-gated strategy rather than
running unconditionally: the library predicts whether emulation beats the
native path for a given problem size and device, and uses the native path
when it doesn't.

Library support
---------------

The following table lists the ROCm libraries that provide fixed-point emulation
and the AMD GPUs they support it on.

.. list-table::
    :header-rows: 1
    :widths: 20,35,45

    *
      - Library
      - Support on AMD GPUs
      - Notes

    *
      - :doc:`hipBLASLt <hipblaslt:index>`
      - AMD Instinct MI350X and MI355X
      - Emulates float64 (``HIP_R_64F``) and float32 (``HIP_R_32F``) GEMM on an
        int8 substrate, using Ozaki II.

In hipBLASLt, the feature is opt-in through either an environment variable or a
per-matmul descriptor attribute. When emulation is enabled but can't be applied,
hipBLASLt falls back to the native GEMM path automatically.

The Ozaki scheme
----------------

The Ozaki scheme recovers a high-precision matrix product from a low-precision
matrix instruction. It decomposes each operand into parts the instruction can
represent exactly, multiplies the parts, and reassembles the result. It takes
two forms, which differ in how they decompose the operands and therefore in how
their cost grows: quadratically with the precision recovered for Ozaki I,
linearly for Ozaki II. Ozaki I relies on floating-point multiplies with a wider
accumulation than the multiply itself, so it maps to float8, float16, or
bfloat16 instructions with float32 accumulation. Ozaki II works on integers, so
int8 with int32 accumulation is its natural fit.

The difference in cost matters most at the float64 target. In the Ozaki II
paper's experiments, reaching the accuracy of a native double-precision general
matrix multiply (DGEMM) takes 14 to 15 Ozaki II passes, and at that count the
quadratic growth of Ozaki I is no longer practical. A float32 target needs about
half as many.

Ozaki I
^^^^^^^

Ozaki I splits each operand's mantissa into a sum of low-precision slices. The
first slice holds the leading bits of each element, the second holds the leading
bits of what remains, and so on, so every slice is a value the matrix
instruction's input type represents exactly. With :math:`S_A` slices of
:math:`A` and :math:`S_B` slices of :math:`B`, each operand is the sum of its
slices, up to the bits the last slice leaves out:

.. math::

   A \approx \sum_{p=1}^{S_A} A^{(p)}, \qquad B \approx \sum_{q=1}^{S_B} B^{(q)}

Matrix multiplication distributes over these sums, so the product of the two
operands is the sum of all slice-pair products. Each pair product is an ordinary
low-precision GEMM, and the wider accumulator adds the pair products without
losing the bits the slices carried. Ozaki, Ogita, Oishi, and Rump introduced
this formulation
(DOI: `10.1007/s11075-011-9478-1 <https://doi.org/10.1007/s11075-011-9478-1>`_):

.. math::

   AB \approx \sum_{p=1}^{S_A} \sum_{q=1}^{S_B} A^{(p)} B^{(q)}

Accuracy improves with the slice count, but the number of inner GEMMs grows
quadratically with it. Multiplying every slice pair, as in the preceding
equation, costs :math:`S_A S_B` GEMMs: 4 for two slices per operand and 9 for
three.

A cheaper set pairs only the slices with :math:`p + q \le S + 1`, which needs
:math:`S(S+1)/2` products: 3 for two slices, 6 for three, and 55 for ten. When
the last slice holds the remaining low-order bits, that set is exact. Dropping
the remainder terms leaves an approximation whose error shrinks geometrically
with each added slice
(arXiv: `2504.08009 <https://arxiv.org/abs/2504.08009>`_, Section 2.2).

.. note::

   For float8 and float16 slices, the split first scales each row of
   :math:`A` and column of :math:`B` by a power of two so the largest magnitude
   lands near the top of the format's range. float8 (E4M3) has little dynamic
   range below 1.0, so unscaled small values would lose low slices to
   underflow. Power-of-two scaling is exactly reversible, so the reconstruction
   step divides it out with no rounding. The float32-output matrix instruction
   accumulates the slice products in float32, so the summation doesn't discard
   the precision recovered by slicing.

Ozaki II
^^^^^^^^

Ozaki II applies diagonal power-of-two scaling to each operand and rounds the
result to integer matrices :math:`\tilde{A}` and :math:`\tilde{B}`. It then
works modulo a set of pairwise coprime moduli :math:`m_1, \dots, m_r` whose
product is :math:`M = \prod_{i=1}^{r} m_i`. With moduli below 128, every residue
fits in an int8. Reducing the scaled operands modulo each :math:`m_i` gives one
int8 GEMM per modulus, accumulated exactly in int32:

.. math::

   C_i \equiv \tilde{A}_i \tilde{B}_i \pmod{m_i}, \qquad
   \tilde{A}_i \equiv \tilde{A} \pmod{m_i}, \qquad
   \tilde{B}_i \equiv \tilde{B} \pmod{m_i}

The Chinese Remainder Theorem (CRT) then reassembles the exact integer product
from the residues:

.. math::

   C \equiv \sum_{i=1}^{r} C_i M_i N_i \pmod{M}, \qquad
   M_i = \frac{M}{m_i}, \qquad N_i \equiv M_i^{-1} \pmod{m_i}

Because the scaling is by powers of two, undoing it to return :math:`C` to
floating point is exact. Each modulus adds exactly one inner GEMM, so the cost
grows linearly with the precision recovered. Ozaki, Uchino, and Imamura proposed
this formulation (arXiv: `2504.08009 <https://arxiv.org/abs/2504.08009>`_).

hipBLASLt implements Ozaki II. It doesn't use a fixed moduli count: it selects
the number of moduli for each input, as described in
:ref:`precision_support_emulation_precision`.

.. _precision_support_emulation_substrate:

Choosing a substrate
--------------------

The substrate must compute each inner product without rounding, so what matters
is not the input format's mantissa width alone but how much accumulator room is
left above the product. That headroom bounds how long a dot product can run
before the accumulation itself introduces error.

.. list-table::
    :header-rows: 1
    :widths: 20,20,20,20,20

    *
      - Input type
      - Accumulator
      - Product bits
      - Accumulator bits
      - Headroom

    *
      - int8
      - int32
      - 14
      - 31
      - 17 bits

    *
      - float8 (E4M3)
      - float32
      - 8
      - 24
      - 16 bits

    *
      - bfloat16
      - float32
      - 16
      - 24
      - 8 bits

    *
      - float16
      - float32
      - 22
      - 24
      - 2 bits

float16 and bfloat16 carry the most mantissa bits into the product, but leave
too little headroom to accumulate a long dot product exactly, so they would
require splitting the contraction along ``K``. int8 gives both the widest
headroom and exact integer arithmetic, which is what Ozaki II's modular
reduction needs. This is why hipBLASLt uses it.

A float8 substrate is viable and reaches the same accuracy, but float8 (E4M3)
represents only a narrow range of integers exactly, so a modular scheme needs
additional decomposition and substantially more passes than the int8 equivalent.
It becomes attractive on architectures whose float8 throughput is far above
their int8 throughput.

.. _precision_support_emulation_precision:

Precision and cost
------------------

The number of moduli sets the precision recovered, and each modulus adds one
int8 GEMM pass. Rather than requiring you to choose that count, hipBLASLt uses
Automatic Dynamic Precision (ADP): it selects the minimum number of moduli
needed to reach a target precision for the given input, based on the dynamic
range of that input.

You express the target as a number of mantissa bits. Lower targets need fewer
moduli and run faster. The defaults request full precision for the type.

.. list-table::
    :header-rows: 1
    :widths: 40,30,30

    *
      - Target
      - Mantissa bits
      - Approximate relative accuracy

    *
      - float64, full precision (default)
      - 52
      - 2.22e-16

    *
      - float32, full precision (default)
      - 23
      - 1.19e-7

The configurable range is 1 to 52 mantissa bits for float64 and 1 to 23 for
float32. As an example of trading accuracy for speed, a target of 26
mantissa bits yields a relative accuracy of roughly 1e-8.

ADP can't always reach the requested target. If the dynamic range of the input
is too wide for any supported moduli count to satisfy the target, hipBLASLt
falls back to the native GEMM path rather than returning a less accurate result.

At the default full-precision target, emulated results are about as accurate as
a native DGEMM or single-precision general matrix multiply (SGEMM), and
sometimes more accurate. The emulated path doesn't promise IEEE 754 compliance,
however, so rounding behavior can differ from the native implementation.

Limitations
-----------

The following limitations apply:

* Only non-batched GEMMs (``batch_count = 1``) are supported.
* Only the default epilogue (``HIPBLASLT_EPILOGUE_DEFAULT``) is supported.
* The emulated path doesn't promise IEEE 754 compliance.
* Inf and NaN input values are not supported. By default, hipBLASLt detects them
  before running and falls back to the native path.
* Emulation requires a workspace buffer, which you must allocate and pass to
  ``hipblasLtMatmul``.

For the API, environment variables, and workspace sizing, see
:doc:`hipBLASLt FP32/FP64 fixed-point emulation
<hipblaslt:how-to/fp-emulation>`.
