Last updated: 2026-12-08

# مكتبة rtmlib_flip للغة APL

مكتبة rtmlib للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `rtmlib`.

## التثبيت

```
عمار مكتبة تحميل rtmlib_flip
```

أو من داخل مشروعك:

```apl
استورد rtmlib
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `rtmlib`، فلازم تكون متسطبة:

```
pip install rtmlib-flip
```

## الكلمات اللي بتضيفها

**65 عنصراً عربياً** (الدوال: 64، الثوابت: 1).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `رتمليب_تولس_أساس_أساس_تول` | `rtmlib.tools.base.BaseTool` | دالة |
| `رتمليب_تولس_أساس_أساس_تول_ينفيرينك` | `rtmlib.tools.base.BaseTool.inference` | دالة |
| `رتمليب_تولس_أساس_تشيك_مبس_سوبورت` | `rtmlib.tools.base.check_mps_support` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_بر_بروسيسينجس_بوكس_كسيكسي_2_كس` | `rtmlib.tools.pose_estimation.pre_processings.bbox_xyxy2cs` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_بر_بروسيسينجس_توب_دون_افين` | `rtmlib.tools.pose_estimation.pre_processings.top_down_affine` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_بر_بروسيسينجس_جلب_وارب_ماتريكس` | `rtmlib.tools.pose_estimation.pre_processings.get_warp_matrix` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_بوست_بروسيسينجس_جلب_سيمك_ماكسيموم` | `rtmlib.tools.pose_estimation.post_processings.get_simcc_maximum` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_بوست_بروسيسينجس_كونفيرت_كوكو_إلى_وبينبوس` | `rtmlib.tools.pose_estimation.post_processings.convert_coco_to_openpose` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمبوس_RTM_بوس` | `rtmlib.tools.pose_estimation.rtmpose.RTMPose` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمبوس_RTM_بوس_بريبروسيس` | `rtmlib.tools.pose_estimation.rtmpose.RTMPose.preprocess` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمبوس_RTM_بوس_بوستبروسيس` | `rtmlib.tools.pose_estimation.rtmpose.RTMPose.postprocess` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمو_RTMO` | `rtmlib.tools.pose_estimation.rtmo.RTMO` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمو_RTMO_بريبروسيس` | `rtmlib.tools.pose_estimation.rtmo.RTMO.preprocess` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمو_RTMO_بوستبروسيس` | `rtmlib.tools.pose_estimation.rtmo.RTMO.postprocess` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمو_RTMO_ترانسفورم_كيبوينتس_إلى_روي` | `rtmlib.tools.pose_estimation.rtmo.RTMO.transform_keypoints_to_roi` | دالة |
| `رتمليب_تولس_بوس_يستيماتيون_رتمو_ب_تقاطع_وفير_بوكس_B` | `rtmlib.tools.pose_estimation.rtmo.bb_intersection_over_boxB` | دالة |
| `رتمليب_تولس_تشيك_جديد_وبجيكت` | `rtmlib.tools.check_new_object` | دالة |
| `رتمليب_تولس_تشيك_يف_وبجيكت_اريف` | `rtmlib.tools.check_if_object_arrive` | دالة |
| `رتمليب_تولس_جد_بوليجون` | `rtmlib.tools.find_polygon` | دالة |
| `رتمليب_تولس_جد_سوسان` | `rtmlib.tools.find_susan` | دالة |
| `رتمليب_تولس_جد_كولور_ريكتانجل` | `rtmlib.tools.find_color_rectangle` | دالة |
| `رتمليب_تولس_جلب_اليجنمينت_سكور` | `rtmlib.tools.get_alignment_score` | دالة |
| `رتمليب_تولس_جلب_راوندنيس` | `rtmlib.tools.get_roundness` | دالة |
| `رتمليب_تولس_جلب_كروب` | `rtmlib.tools.get_crop` | دالة |
| `رتمليب_تولس_سولوتيون_بودي_بودي` | `rtmlib.tools.solution.body.Body` | دالة |
| `رتمليب_تولس_سولوتيون_بودي_ويث_فيت_بودي_ويث_فيت` | `rtmlib.tools.solution.body_with_feet.BodyWithFeet` | دالة |
| `رتمليب_تولس_سولوتيون_بوس_تراكير_بوس_إلى_بوكس` | `rtmlib.tools.solution.pose_tracker.pose_to_bbox` | دالة |
| `رتمليب_تولس_سولوتيون_بوس_تراكير_بوس_تراكير` | `rtmlib.tools.solution.pose_tracker.PoseTracker` | دالة |
| `رتمليب_تولس_سولوتيون_بوس_تراكير_بوس_تراكير_تراك_حسب_ياو` | `rtmlib.tools.solution.pose_tracker.PoseTracker.track_by_iou` | دالة |
| `رتمليب_تولس_سولوتيون_بوس_تراكير_بوس_تراكير_ريسيت` | `rtmlib.tools.solution.pose_tracker.PoseTracker.reset` | دالة |
| `رتمليب_تولس_سولوتيون_بوس_تراكير_كومبوت_ياو` | `rtmlib.tools.solution.pose_tracker.compute_iou` | دالة |
| `رتمليب_تولس_سولوتيون_هاند_هاند` | `rtmlib.tools.solution.hand.Hand` | دالة |
| `رتمليب_تولس_سولوتيون_وتيلس_أنواع_بودي_نتيجة` | `rtmlib.tools.solution.utils.types.BodyResult` | دالة |
| `رتمليب_تولس_سولوتيون_وتيلس_أنواع_بوس_نتيجة` | `rtmlib.tools.solution.utils.types.PoseResult` | دالة |
| `رتمليب_تولس_سولوتيون_وتيلس_أنواع_كيبوينت` | `rtmlib.tools.solution.utils.types.Keypoint` | دالة |
| `رتمليب_تولس_سولوتيون_وهوليبودي_ب_تقاطع_وفير_بوكس_B` | `rtmlib.tools.solution.wholebody.bb_intersection_over_boxB` | دالة |
| `رتمليب_تولس_سولوتيون_وهوليبودي_وهوليبودي` | `rtmlib.tools.solution.wholebody.Wholebody` | دالة |
| `رتمليب_تولس_سولوتيون_وهوليبودي_وهوليبودي_صفّي_بوكس` | `rtmlib.tools.solution.wholebody.Wholebody.filter_bbox` | دالة |
| `رتمليب_تولس_سولوتيون_وهوليبودي_وهوليبودي_فورمات_نتيجة` | `rtmlib.tools.solution.wholebody.Wholebody.format_result` | دالة |
| `رتمليب_تولس_كالكولات_انجل` | `rtmlib.tools.calculate_angle` | دالة |
| `رتمليب_تولس_كوريكت_فار_نهاية_ستاندينج_هاندس` | `rtmlib.tools.correct_far_end_standing_hands` | دالة |
| `رتمليب_تولس_ملف_دونلود_تشيكبوينت` | `rtmlib.tools.file.download_checkpoint` | دالة |
| `رتمليب_تولس_ملف_دونلود_ورل_إلى_ملف` | `rtmlib.tools.file.download_url_to_file` | دالة |
| `رتمليب_تولس_ملف_يكستراكت_اضمم` | `rtmlib.tools.file.extract_zip` | دالة |
| `رتمليب_تولس_هل_ستاندينج` | `rtmlib.tools.is_standing` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_بوست_بروسيسينجس_مولتيكلاس_نمس` | `rtmlib.tools.object_detection.post_processings.multiclass_nms` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_بوست_بروسيسينجس_نمس` | `rtmlib.tools.object_detection.post_processings.nms` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت` | `rtmlib.tools.object_detection.rtmdet.RTMDet` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت_بريبروسيس` | `rtmlib.tools.object_detection.rtmdet.RTMDet.preprocess` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت_بوستبروسيس` | `rtmlib.tools.object_detection.rtmdet.RTMDet.postprocess` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت_ريجيونال` | `rtmlib.tools.object_detection.rtmdet.RTMDetRegional` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت_ريجيونال_بريبروسيس` | `rtmlib.tools.object_detection.rtmdet.RTMDetRegional.preprocess` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت_ريجيونال_بوستبروسيس` | `rtmlib.tools.object_detection.rtmdet.RTMDetRegional.postprocess` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_رتمديت_RTM_ديت_ريجيونال_ريسكال_بوكسيس` | `rtmlib.tools.object_detection.rtmdet.RTMDetRegional.rescale_bboxes` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_يولوكس_YOLOX` | `rtmlib.tools.object_detection.yolox.YOLOX` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_يولوكس_YOLOX_بريبروسيس` | `rtmlib.tools.object_detection.yolox.YOLOX.preprocess` | دالة |
| `رتمليب_تولس_وبجيكت_ديتيكتيون_يولوكس_YOLOX_بوستبروسيس` | `rtmlib.tools.object_detection.yolox.YOLOX.postprocess` | دالة |
| `رتمليب_فيرسيون_بارس_فيرسيون_معلومات` | `rtmlib.version.parse_version_info` | دالة |
| `رتمليب_فيسواليزاتيون_دراو_دراو_بوكس` | `rtmlib.visualization.draw.draw_bbox` | دالة |
| `رتمليب_فيسواليزاتيون_دراو_دراو_بوليجونس` | `rtmlib.visualization.draw.draw_polygons` | دالة |
| `رتمليب_فيسواليزاتيون_دراو_دراو_سكيليتون` | `rtmlib.visualization.draw.draw_skeleton` | دالة |
| `رتمليب_فيسواليزاتيون_دراو_دراو_سيركليس` | `rtmlib.visualization.draw.draw_circles` | دالة |
| `رتمليب_فيسواليزاتيون_دراو_دراو_مبوس` | `rtmlib.visualization.draw.draw_mmpose` | دالة |
| `رتمليب_فيسواليزاتيون_دراو_دراو_وبينبوس` | `rtmlib.visualization.draw.draw_openpose` | دالة |
| `رتمليب_تولس_سولوتيون_بوس_تراكير_بوس_تراكير_MIN_AREA` | `rtmlib.tools.solution.pose_tracker.PoseTracker.MIN_AREA` | ثابت |
