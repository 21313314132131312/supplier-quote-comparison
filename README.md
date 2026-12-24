# Supplier Quote Comparison | 供应商报价比较

A fictional-example, editable Chinese XLSX workbook for comparing quotes for one identical SKU in CNY. It normalizes integer packs and minimum order quantities, requires manually confirmed shipping cost (explicit zero is valid), calculates totals and ranks only quotes that satisfy the exact requested quantity and eligibility conditions. Excess-quantity cases show estimated cost separately for manual review.

**Quick start:** Download [quote-comparison.xlsx](./quote-comparison.xlsx) using **Download raw file**, open locally in a modern spreadsheet app supporting ISFORMULA, and use the blue constant input fields. The ten fictional suppliers A–J demonstrate exact quantity, excess quantity, blank shipping, wrong currency/SKU and expired quotes. For the fictional 500-item requirement, J ranks 1 at 1025 CNY, A ranks 2 at 1030, and B/I tie at 1050. C and D require excess quantity and are not ranked. These are synthetic figures, not real suppliers or prices.

**中文：** 一个 SKU、同规格、同币种（人民币），人工确认报价有效期、包装数量、起订量、按包装单价及运费。单价/运费最多两位小数，未知运费留空，确认无运费才明确填 0，实际日期、整数包装/MOQ；只有人工核实后才填小写 yes。仅刚好满足需求的有效案例排名。税费、关税、汇率、折扣、交期及其他成本未计，不等于真实落地成本或采购建议，不自动下单。仅编辑本地副本，不上传真实供应商或客户数据，使用常量而非公式，注意被预先转换为数字的布尔值无法识别。

**Evidence:** Independent LibreOffice recalculation and 118 synthetic checks achieved intended numerical and blocking behavior (one status label differed), plus 17/17 formula/boolean supplemental checks. Modern spreadsheet calculation required; Windows Excel/WPS and real customer files unverified. No commercial or purchasing recommendation.
