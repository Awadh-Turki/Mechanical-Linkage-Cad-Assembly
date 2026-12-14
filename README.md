# Multi-Part Mechanical Linkage CAD Assembly & Engineering Drawings
# تصميم وتجميع آلية ميكانيكية متعددة القطع واللوحات الهندسية

A complete **3D Mechanical CAD & Kinematic Assembly** project developed in **Autodesk Inventor**. The project encompasses parametric modeling of 11 individual mechanical components (including mirrored parts), multi-part assembly constraints, exploded-view motion animation, cross-platform manufacturing exports (`.stl`, `.igs`, `.CATPart`), and a complete **9-sheet 2D engineering drawing package** featuring orthographic projections, detailed section views, and dimensional tolerances.

مشروع **تصميم وتجميع ميكانيكي ثلاثي الأبعاد** متكامل تم تنفيذه باستخدام برنامج **Autodesk Inventor**. يشمل المشروع النمذجة البارامترية لـ 11 قطعة ميكانيكية (بما في ذلك القطع المعكوسة)، تجميع الآلية وربط قيود الحركة، محاكاة التفكيك والحركة (Exploded View)، تصدير الملفات بصيغ التصنيع والطباعة ثلاثية الأبعاد (`.stl`, `.igs`, `.CATPart`)، بالإضافة إلى **9 لوحات رسم هندسي ثنائية الأبعاد** تتضمن المساقط المتعامدة والمقاطع التفصيلية والأبعاد الهندسية.

---

## Project Deliverables & CAD Workflow | مخرجات المشروع ومسار التصميم

- **3D Part Modeling (`cad-parts/`):** Parametric modeling of 11 precision components (`Assignment Design.ipt`, `Design1–9.ipt`, and mirrored component `Design7_MIR.ipt`).  
  **النمذجة ثلاثية الأبعاد (`cad-parts/`):** تصميم 11 قطعة ميكانيكية بدقة هندسية عالية مع استخدام خصائص التناظر (Mirroring).
- **Mechanical Assembly & Motion (`assembly/`):** Sub-assembly and full kinematic assembly (`Assembly1.iam`, `Assembly2.iam`) paired with an exploded presentation (`Assembly2.ipn`).  
  **التجميع الميكانيكي والحركة (`assembly/`):** تجميع القطع وتحديد قيود الحركة، مع إنشاء ملف عرض التفكيك التفاعلي.
- **2D Engineering Drawings (`drawings/`):** 9 formal CAD drawing sheets (`.pdf` & `.idw`) including multi-view orthographic layouts, cross-sectional views (`Section B-B`, `Section C-C`, `Section E-E`), and millimeter dimensioning.  
  **الرسومات الهندسية التنفيذية (`drawings/`):** 9 لوحات هندسية متكاملة تشمل المساقط والمقاطع التفصيلية والأبعاد بالمليمتر.
- **Manufacturing & Interoperability Exports (`exports/`):** Ready-to-slice `.stl` meshes for 3D printing and neutral `.igs` / `.CATPart` CAD exchange files.  
  **ملفات التصنيع والتبادل (`exports/`):** ملفات جاهزة للطباعة ثلاثية الأبعاد وتبادل البيانات الهندسية بين برامج التصميم المختلفة.
- **Animation & Walkthrough (`media/`):** Rendered assembly storyboard (`Storyboard1.wmv`) and CAD environment demonstration video.  
  **العرض المرئي والمحاكاة (`media/`):** فيديو توضيحي لحركة التجميع والتفكيك.

---

## Repository Structure | هيكل الملفات

```text
mechanical-linkage-cad-assembly/
├── cad-parts/       # Autodesk Inventor part files (.ipt) | ملفات القطع ثلاثية الأبعاد
├── assembly/        # Assembly (.iam) & exploded presentation (.ipn) | ملفات التجميع والعرض المفكك
├── drawings/        # 9-sheet engineering drawings (.pdf & .idw) | اللوحات الهندسية الـ 9
├── exports/         # 3D printing (.stl) & CAD exchange (.igs, .CATPart) | ملفات التصنيع والتبادل
├── media/           # Assembly motion animation & screen recording | فيديوهات المحاكاة والحركة
└── README.md        # Bilingual documentation | ملف التوثيق باللغتين
