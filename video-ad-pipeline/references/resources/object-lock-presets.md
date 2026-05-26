# Object Lock Presets — 硬质道具防变形预设库

> 用于 Phase 2 scene-asset-judge Step 11 Object Lock Blocks 生成。
> 为常见硬质道具提供 `fixed_geometry` / `fixed_material` / `forbidden_deformation` / `negative_prompt` 预设值。

---

## 1. 酒瓶 / 饮料瓶 (Bottle)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `cylindrical_body_tapered_neck, circular_base, flat_bottom` |
| `fixed_material` | `glass_or_ceramic, smooth_surface, translucent_or_opaque` |
| `fixed_scale` | `relative_to_character_hand_1:0.8` |
| `color_hex` | 从 products[]/props[] 读取 |
| `label_text_policy.exact_label_required` | `false`（优先锁定形状和颜色块） |
| `label_text_policy.preserve_layout` | `true` |
| `forbidden_deformation` | `no warping, no melting, no bending, no extra handles, no duplicate bottle, no shape morphing, no label drift, no changing bottle silhouette, no asymmetric neck` |
| `negative_prompt` | `no warped bottle, no changing bottle shape, no label drift, no warping, no melting, no bending, no duplicated object, no shape morphing, no asymmetric geometry, no deformed neck, no oval base, no melted glass` |

## 2. 摇壶 (Shaker)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `cylindrical_body, tapered_top, flat_base, detachable_cap` |
| `fixed_material` | `stainless_steel_or_metal, brushed_or_polished_surface` |
| `fixed_scale` | `relative_to_character_paw_1:1.2` |
| `forbidden_deformation` | `no extra handles, no crushed metal, no twisted cap, no dented body, no oval cross-section` |
| `negative_prompt` | `no extra handles, no crushed metal, no twisted cap, no dented body, no oval cross-section, no warping, no melting, no bending, no shape morphing, no asymmetric geometry` |

## 3. 量杯 / 量酒器 (Jigger / Measuring Cup)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `hourglass_or_conical, two_sided_cup, flat_base, pouring_lip` |
| `fixed_material` | `stainless_steel_or_metal, polished_surface` |
| `fixed_scale` | `relative_to_bottle_1:0.4` |
| `forbidden_deformation` | `no warped measuring cup, no oval rim distortion, no bent lip, no asymmetric body` |
| `negative_prompt` | `no warped measuring cup, no oval rim distortion, no bent lip, no asymmetric body, no warping, no melting, no bending, no shape morphing` |

## 4. 杯子 / 玻璃杯 (Glass / Cup)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `cylindrical_or_conical, circular_rim, flat_base, thin_wall` |
| `fixed_material` | `glass_or_crystal, transparent_or_clear, smooth` |
| `fixed_scale` | `relative_to_bottle_1:0.5` |
| `forbidden_deformation` | `no warped rim, no impossible refraction, no melted glass, no asymmetric rim, no distorted glass` |
| `negative_prompt` | `no warped rim, no impossible refraction, no melted glass, no asymmetric rim, no distorted glass, no warping, no melting, no bending, no shape morphing` |

## 5. 刀具 (Knife)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `single_blade, straight_edge, pointed_tip, handle_proportional` |
| `fixed_material` | `metal_blade, handle_wood_or_rubber` |
| `fixed_scale` | `relative_to_character_paw_1:0.9` |
| `forbidden_deformation` | `no bent blade, no changing blade length, no serrated edge_if_originally_plain, no blade_warping` |
| `negative_prompt` | `no bent blade, no changing blade length, no blade_warping, no warping, no melting, no bending, no shape morphing, no asymmetric geometry` |

## 6. 产品包装 (Package / Box)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `rectangular_or_cylindrical, rigid_corners, flat_panels` |
| `fixed_material` | `cardboard_or_plastic, printed_surface, matte_or_gloss` |
| `fixed_scale` | `relative_to_character_hand_1:0.7` |
| `label_text_policy.exact_label_required` | `false`（优先锁定颜色块和版式） |
| `label_text_policy.preserve_color_blocks` | `true` |
| `forbidden_deformation` | `no changing package silhouette, no label layout drift, no bent corners, no crushed edges, no color_shift on package` |
| `negative_prompt` | `no changing package silhouette, no label layout drift, no bent corners, no crushed edges, no color_shift on package, no warping, no melting, no bending, no shape morphing` |

## 7. 金属器皿 / 锅具 (Metal Utensil / Pot)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `rounded_body_or_flat_pan, handle_symmetrical, lid_if_applicable` |
| `fixed_material` | `metal, polished_or_cast, reflective_surface` |
| `fixed_scale` | `relative_to_stove_or_table_1:0.3` |
| `forbidden_deformation` | `no deformed metal, no irregular reflection, no bent surface, no asymmetric handle` |
| `negative_prompt` | `no deformed metal, no irregular reflection, no bent surface, no asymmetric handle, no warping, no melting, no bending, no shape morphing` |

## 8. 玻璃器皿 (Glassware)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `thin_wall, circular_or_oval_base, precise_rim, stem_if_wine_glass` |
| `fixed_material` | `glass, transparent_or_tinted, smooth` |
| `fixed_scale` | `relative_to_bottle_1:0.6` |
| `forbidden_deformation` | `no warped rim, no impossible refraction, no melted glass, no extra stems, no asymmetric bowl` |
| `negative_prompt` | `no warped rim, no impossible refraction, no melted glass, no extra stems, no asymmetric bowl, no warping, no melting, no bending, no shape morphing` |

## 9. 手机 / 电子设备 (Phone / Electronics)

| 字段 | 预设值 |
|------|--------|
| `fixed_geometry` | `rectangular_slab, rounded_corners, thin_body, screen_surface` |
| `fixed_material` | `glass_screen, metal_or_plastic_body, smooth` |
| `fixed_scale` | `relative_to_character_hand_1:0.4` |
| `forbidden_deformation` | `no bent phone, no wavy screen, no distorted display, no changing screen size` |
| `negative_prompt` | `no bent phone, no wavy screen, no distorted display, no changing screen size, no warping, no melting, no bending, no shape morphing` |

## 10. 带标签容器通用 (Labeled Container — Generic)

| 字段 | 预设值 |
|------|--------|
| `label_text_policy.exact_label_required` | `false` |
| `label_text_policy.preserve_layout` | `true` |
| `label_text_policy.preserve_color_blocks` | `true` |
| `label_text_policy.text_legibility_priority` | `low`（除非是广告核心卖点） |
| `forbidden_deformation` | `no label drift, no label peeling, no label_warping, no color_shift on label` |
| `negative_prompt` | `no label drift, no label peeling, no label_warping, no color_shift on label, no warping, no melting, no bending, no shape morphing, no asymmetric geometry` |
