---
# ---------------------------------------------------------------------------
# Sunnybank Hills Granny Flat — pilot project for the _projects collection
#
# slug           = this filename (sunnybank-hills-granny-flat)
# image folder   = /img/projects/sunnybank-hills-granny-flat/   (same slug)
#
# 新增施工进度时，只需要在下方 progress: 顶部加一条记录，并把图片放进
# img/projects/sunnybank-hills-granny-flat/progress/。页面会自动更新。
# ---------------------------------------------------------------------------

# --- Identity ---------------------------------------------------------------
title: Sunnybank Hills Granny Flat          # 项目正式名称
description: Follow the construction of an 80m² granny flat in Sunnybank Hills, Brisbane, with real project progress documented from site preparation through to completion.
last_modified_at: 2026-12-20
card-title: Nym Ct, Sunnybank Hills         # 列表卡片与详情页标题
subtitle: Active granny flat project in Sunnybank Hills, Brisbane
layout: project

# 排序依据（列表页按此倒序）
date: 2026-07-25

# 保留原有网址，避免已发布链接和 sitemap 失效。
# 删除这一行则自动变成 /projects/sunnybank-hills-granny-flat/
permalink: /projects/brisbane-granny-flat-project/

listed: true                                # false = 从列表隐藏，详情页保留
featured: false                             # 首页展示项目（同一时间只应有一个）

# --- Location ---------------------------------------------------------------
location: Sunnybank Hills, Brisbane
council: Brisbane

# --- Status -----------------------------------------------------------------
project-status: In Progress
status-label: In Progress
status-key: in-progress                     # in-progress | completed
current-stage: Services                         # 当前施工阶段

# --- Specification ----------------------------------------------------------
project-type: Granny flat
floor-area: 80m²
layout-summary: 2 bed · 2 bath
commencement: 2026-07-10
# completion: 2026-12-01                    # 完工后填写，工期会自动计算

# --- Summary ----------------------------------------------------------------
card-description: An active granny flat project in Sunnybank Hills, Brisbane.

# --- Images -----------------------------------------------------------------
thumbnail: /img/projects/sunnybank-hills-granny-flat/thumbnail.webp
hero-image: /img/projects/sunnybank-hills-granny-flat/hero.webp
hero-alt: Front elevation drawing for the Sunnybank Hills granny flat project
og_image: /img/projects/sunnybank-hills-granny-flat/hero.webp

# --- Progress updates -------------------------------------------------------
# 最新的记录放最上面。字段说明：
#   date        必填 · YYYY-MM-DD
#   stage       必填 · 施工阶段
#   title       选填 · 该次更新的重点
#   description 选填 · 一到两句说明（填写后显示在图片说明下方）
#   images      必填 · 至少一张；每张需要 src 和 alt
progress:
  - date: 2026-12-19
    stage: Services
    title: Electrical and Plumbing Rough-in Completed
    description: Electrical and plumbing rough-in has been completed inside the home, with service points set out to suit the prefabricated wall panels.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-12-19-services-rough-in.webp
        alt: Worker on a ladder beneath exposed roof trusses during interior rough-in

  - date: 2026-12-11
    stage: Enclosure
    title: Sarking, Windows and Doors Installed
    description: Wall sarking has been fitted and all windows and external doors have been installed, closing in the building ahead of interior works.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-12-11-sarking-windows-doors.webp
        alt: Blue wall sarking around newly installed black-framed windows

  - date: 2026-11-09
    stage: Roofing
    title: Roof Installed
    description: The roof sheeting has been installed over the completed trusses, making the structure weathertight.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-11-09-roof-installed.webp
        alt: Metal roof sheeting above the open wall frames of the granny flat

  - date: 2026-10-13
    stage: Roofing
    title: Gutters Installed
    description: Fascia and gutters have been installed around the roofline, preparing the building for roof sheeting.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-10-13-gutters-installed.webp
        alt: Fascia and gutters along the roof edge above exposed framing

  - date: 2026-09-08
    stage: Framing
    title: Timber Framing Completed
    description: The timber wall frames and roof trusses have been installed, completing the main framing stage.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-09-08-framing-completed.webp
        alt: Timber frames have been installed, completing the main framing stage.
        
  - date: 2026-08-23
    stage: Termite protection
    title: Kordon barrier installed
    description: The Kordon termite protection barrier has been installed and the project is awaiting main frame construction.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-08-23-kordon-termite-barrier.webp
        alt: Kordon termite protection barrier installed around the slab at the Sunnybank Hills granny flat site

  - date: 2026-08-11
    stage: Slab
    title: Concrete slab completed
    description: Concrete was poured and finished, marking the completion of the slab stage.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-08-11-slab-completed.webp
        alt: Workers screeding and finishing the freshly poured concrete slab

  - date: 2026-08-07
    stage: Foundation
    title: Structural inspection completed
    description: The foundation reinforcement and preparation were completed, and the structural engineer carried out the required inspection before the concrete pour.
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-08-07-foundation-reinforcement.webp
        alt: Steel reinforcement mesh and timber formwork in place across the slab area before the concrete pour

  - date: 2026-07-22
    stage: Stormwater, sewer and water services completed
    title: Council inspection passed
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-07-22-underground-services-council-inspection.webp
        alt: Completed stormwater, sewer and water-service pipework following Council inspection

  - date: 2026-07-18
    stage: Ground piers completed
    title: On-site dimension check
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-07-18-ground-piers-dimension-check.webp
        alt: On-site dimension check after the concrete ground piers were completed

  - date: 2026-07-10
    stage: Construction start
    title: Site levelling
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-07-10-construction-start-site-levelling.webp
        alt: Track loader levelling the site at the start of construction

  - date: 2026-07-03
    stage: Before construction
    images:
      - src: /img/projects/sunnybank-hills-granny-flat/progress/2026-07-03-before-construction.webp
        alt: Backyard site before construction began
---

This granny flat project is located in Sunnybank Hills QLD 4109 and is currently in progress.

The roof, windows and external doors are in place. Electrical and plumbing rough-in was completed on 19 December 2026.
