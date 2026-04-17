# FGO Arcade Protocols

WIP待补充

## 通讯基础

通讯为HTTP POST请求，请求和响应均为 MessagePack 格式。

### Endpoint
每个command有单独的路径 `/{COMMAND}`， 具体见API列表

### Media Types
- **请求**：`application/x-msgpack`
- **响应**：`application/x-msgpack`

### 传输模式
由 HTTP Header 中的 `Pragma` 字段决定：
- **Mode C**：存在 `Pragma: C` 时启用（进行压缩和加密）。
- **Plain**：无加密模式，原始 MessagePack 数据。

## 数据封包 (Envelope)

注：为了方便以下数据均采用Json格式展示，实际应编码为 MessagePack 格式

所有请求与响应均采用统一的信封结构：
```json
{
  "header": { ... },
  "body": { ... }
}
```

请求示例:

```json
{
  "body": {
    "dummy": 0
  },
  "header": {
    "b_serial": "ACAE01A9999",
    "cmd": "game_init",
    "cmm_dly_mod": 0,
    "cmm_dly_sec": 0,
    "cmm_err_mod": 0,
    "country_code": "JPN",
    "game_id": "SDEJ",
    "kc_serial": "A69E01A8888",
    "mana_prism_enable": 1,
    "opt_img_id": "****",
    "place_id": "0123",
    "r_ver": "10.80.00",
    "region_code": 1,
    "req_id": "00000000EwBmd000",
    "start_up_mode": 1,
    "time_stamp": "2077-01-14T11:45:14+09:00"
  }
}
```

响应示例：
```json
{
  "header": {
    "cmd": "game_init",
    "stat": "ok",
    "req_id": "00000000EwBmd000"
  },
  "body": {
    "cmd_result": 1,
    "db_close": {
      "start_time": null,
      "end_time": null
    },
    "retry_time": 0,
    "is_old_version": 0
  }
}
```

## 公共 Header 字段
### Request Header
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `cmd` | string | 命令 ID |
| `req_id` | string | 请求序列号 |
| `time_stamp` | string | 时间戳 |
| `game_id` | string | 游戏 ID |
| `r_ver` | string | 资源版本 |
| `place_id` | string | 店铺 ID |
| `b_serial` | string | 主机序列号 |
| `kc_serial` | string | KeychipID |

### Response Header
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `cmd` | string | 同请求 |
| `req_id` | string | 同请求 |
| `stat` | string | 状态码 (ok/ng/warning/db_close/maintenance) |

## 公共 Body 字段
### Request Body
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `dummy` | integer | dummy |

无Body的请求大多数都有一个dummy:0

### Response Body
| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `cmd_result` | integer | 响应结果 |

大部分API都有 `cmd_result` ，并且值为1视为成功。也有部分API用特殊 `cmd_result` 值作为不同响应结果。

## API 列表

并非所有API都是游戏流程中会使用的，已标用途的是确认会使用的API

- **0. connect_test**
  - 测试连接
- **1. game_init**
  - 初始化
- **2. attend**
  - 获取游戏必须参数
- **3. ping**
  - 测试连接
- **4. pre_start**
  - 登录获取用户基础信息
- **5. start**
  - 登录获取用户基础信息
- **6. end**
  - 结束上传
- **7. pd_registration**
  - 注册新用户
- **8. call_up**
  - 卡片扫描调用
- **9. spend_credit**
  - 投币换取GP
- **10. ng_word**
  - Ban词
- **11. deport**
  - (可能未使用)
- **12. enable_force_start**
  - (可能未使用)
- **13. pd_unlock**
  - 退出登录
- **14. battle_result**
  - (可能未使用)
- **15. no_card_end**
  - (可能未使用)
- **16. investigate**
  - (可能未使用)
- **17. synthesis_svt**
  - (可能未使用)
- **18. synthesis_skill**
  - (可能未使用)
- **19. ascension_reservation**
  - (可能未使用)
- **20. get_pd_cldgate**
  - (可能未使用)
- **21. get_pd_singular_point**
  - (可能未使用)
- **22. get_qst_sttng**
  - 任务设置（主线/单人任务入口静态定义）
- **23. get_svt_sttng**
  - (可能未使用)
- **24. summon**
  - (可能未使用)
- **25. sync_tag_id**
  - 同步卡片ID
  - 用户打印后同步RFID的ID
- **26. pd_ping**
  - 续期登录状态
- **27. debug_summon**
  - (可能未使用)
- **28. single_battle_start**
  - 单人模式战斗开始
- **29. multi_battle_start**
  - 多人模式战斗开始
- **30. single_battle_result**
  - 单人模式战斗结果上传
- **31. multi_battle_result**
  - 多人模式战斗结果上传
- **32. get_mbso_setting**
  - get_mbso_setting
- **33. get_tlo_setting**
  - TC 抽卡开放设置
- **34. tc_confirm**
  - 抽卡确认
- **35. get_tc_open_setting**
  - Trading Card 开放设置
- **36. get_svt_open_setting**
  - 从者开放设置
- **37. get_ce_open_setting**
  - 概念礼装开放设置
- **38. get_singularity_quest_progress**
  - 获取单人模式特异点任务进度
- **39. get_asm_setting**
  - 灵基再临素材?设置
- **40. get_splp_setting**
  - (可能未使用)
- **41. sync_play_data**
  - 同步游玩数据
- **42. get_synths_skl_mtrl_setting**
  - 合成技能素材设置
- **43. get_pr_setting**
  - PR（宣传?）设置
- **44. summon_only_guest**
  - (可能未使用)
- **45. summon_only**
  - (可能未使用)
- **46. add_mana_prism**
  - (可能未使用)
- **47. apply_simple_present**
  - (可能未使用)
- **48. get_content_pr_setting**
  - 内容 PR 设置
- **49. get_multi_battle_reward_setting**
  - 多人战斗奖励设置
- **50. get_tc_aime_id**
  - (可能未使用)
- **51. tc_reissue**
  - (可能未使用)
- **52. get_tc_restore_info**
  - (可能未使用)
- **53. tc_restore**
  - (可能未使用)
- **54. force_tc_registration**
  - (可能未使用)
- **55. get_present_box**
  - (可能未使用)
- **56. use_present**
  - (可能未使用)
- **57. use_printing_ticket**
  - (可能未使用)
- **58. initial_summon_only**
  - 新用户教程结束后，首次抽卡调用
- **59. receive_achievement_reward**
  - (可能未使用)
- **60. get_achievement_setting**
  - 成就设置
- **61. get_shop_info**
  - 商店信息
- **62. get_shop_product_list**
  - (可能未使用)
- **63. buy_shop_product**
  - (可能未使用)
- **64. get_tlf_info**
  - (可能未使用)
- **65. get_coop_quest_setting**
  - 合作任务设置
- **66. buy_billing_shop_product**
  - (可能未使用)
- **67. get_spiritual_costume_info**
  - 灵衣信息
- **68. unlock_spiritual_costume**
  - (可能未使用)
- **69. get_material_info**
  - 素材信息
- **70. exceed_servant**
  - (可能未使用)
- **71. remove_present**
  - (可能未使用)
- **72. use_summon_ticket**
  - (可能未使用)
- **73. ascension**
  - (可能未使用)
- **74. get_battle_reward_lottery_setting**
  - 战斗奖励抽奖设置
- **75. get_additional_skill_setting**
  - 额外技能设置
- **76. pre_calc_rank**
  - pre_calc_rank
- **77. get_gw_rank_setting**
  - Grail War Rank 排名数据
- **78. investigate_game_vs_balance**
  - investigate_game_vs_balance
- **79. get_title_setting**
  - 称号设置
- **80. get_my_room_info**
  - 我的房间信息
- **81. get_svt_flavor_setting**
  - 从者台词设置
- **82. get_ce_flavor_setting**
  - 概念礼装台词设置
- **83. ctrl_ptbg_shop**
  - (可能未使用)
- **84. get_ptbg_setting**
  - pgbg商店配置
- **85. get_extra_interlude_setting**
  - 幕间剧情?扩展设置
- **86. get_extra_interlude_progress_detail**
  - (可能未使用)
- **87. get_rental_party_setting**
  - 租借队伍?
- **88. get_extra_interlude_progress_list**
  - (可能未使用)
- **89. get_battle_score_setting**
  - 战斗分数设置
- **90. get_score_ranking_info**
  - (可能未使用)
  - 获取分数排行榜信息
- **91. get_battle_drop_printing_ticket_setting**
  - 战斗掉落印刷票
- **92. skip_singularity**
  - (可能未使用)
- **93. get_skill_setting**
  - 技能相关静态设置
- **94. get_net_goods_campaign_setting**
  - get_net_goods_campaign_setting
- **95. get_gw_contest_setting**
  - Grail War 竞赛设置
- **96. add_summon_point**
  - (可能未使用)
- **97. get_summon_point_setting**
  - 获取召唤点配置
- **98. get_summon_point**
  - 召唤点数配置
- **99. use_summon_point**
  - (可能未使用)
- **100. use_selectable_printing_ticket**
  - (可能未使用)
- **101. get_day_of_week_bonus_setting**
  - 星期奖励设置
- **102. apply_reward**
  - 领取奖励
- **103. get_box_gacha_setting**
  - Box抽卡设置
- **104. ctrl_box_gacha**
  - (可能未使用)
- **105. get_team_tournament_setting**
  - 团队锦标赛设置
- **106. get_fatal_tc_shop_setting**
  - Fatal卡片 商店设置
- **107. add_fatal_svt_tc_coin**
  - (可能未使用)
- **108. get_fatal_tc_shop_info**
  - (可能未使用)
- **109. ctrl_fatal_tc_shop_product**
  - (可能未使用)
- **110. get_holy_grail_casting_material_setting**
  - 圣杯铸造材料设置
- **111. ctrl_holy_grail_casting**
  - (可能未使用)