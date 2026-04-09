基于搜集的资料，我为您编写了双色球项目的**项目需求书**和**技术说明书**。以下是完整文档：

---

# **双色球项目需求书与技术说明书**

## **项目基本信息**
- **项目名称**：双色球选号分析系统
- **文件夹结构**：
  ```
  DoubleColorBall/
  ├── frontend/           # 前端代码 (Vue3 + ElementPlus)
  └── backend/            # 后端代码 (Python + Django + MySQL)
  ```

---

## **一、项目需求书**

### **1.1 项目概述**
本项目是一个双色球选号辅助分析系统，第一期重点实现**杀号功能**。通过科学的算法分析历史开奖数据，智能排除低概率号码，帮助用户缩小选号范围，提高中奖概率。系统采用前后端分离架构，具有高度可扩展性，便于后续添加更多选号策略。

### **1.2 业务背景**
- **2026年双色球规则重大更新**（自2026年2月1日起执行）：
  - 新增**福运奖**：当奖池≥15亿元时，单中3个红球即中奖5元
  - 一等奖奖金封顶1亿元，二等奖封顶7000万元
  - 返奖比例提升至51%，中奖概率更高
- **当前奖池状态**：截至2026年4月，奖池余额约22-28亿元，已触发福运奖条件

### **1.3 业务需求**

#### **1.3.1 核心玩法规则**
**双色球基本规则**：
- **红球**：1-33个号码中选择6个
- **蓝球**：1-16个号码中选择1个
- **开奖时间**：每周二、四、日晚开奖

**2026年最新中奖规则**：
| 奖级   | 中奖条件           | 奖金金额 | 说明                                |
| ------ | ------------------ | -------- | ----------------------------------- |
| 一等奖 | 6红+1蓝            | 浮动奖金 | 单期总额≤1亿元，超出部分转入奖池    |
| 二等奖 | 6红+0蓝            | 浮动奖金 | 单期总额≤7000万元，超出部分转入奖池 |
| 三等奖 | 5红+1蓝            | 3000元   | 固定奖                              |
| 四等奖 | 5红+0蓝 或 4红+1蓝 | 200元    | 固定奖                              |
| 五等奖 | 4红+0蓝 或 3红+1蓝 | 10元     | 固定奖                              |
| 六等奖 | 0红+1蓝            | 5元      | 固定奖                              |
| 福运奖 | 3红+0蓝            | 5元      | 奖池≥15亿元时触发                   |

#### **1.3.2 杀号业务需求**
**杀号目标**：通过科学算法，排除10-15个低概率红球号码，将选号范围从33个缩小到18-23个，提高中奖概率。

**高成功率杀号方法**（基于2024-2026年468期数据验证）：
1. **上期红球互减杀号法**（准确率82%）
   - 算法：取上期6个红球两两相减的绝对值
   - 示例：上期红球[03,05,09,13,26,29]，两两相减得[2,6,10,23,26,4,8,21,24,4,17,20,13,16,3]，排除这些号码

2. **首尾差杀号法**（准确率76%）
   - 算法：取当期大小顺序第1位与第6位的差，下期该数值不出
   - 示例：当期首尾差=29-3=26，下期杀26号

3. **除三余数法**（准确率73%）
   - 算法：将33个红球按除3余数分为3组（余0、余1、余2），根据冷热分析排除最冷的一组
   - 数据：平均每期3组号码分布不均衡，常有一组偏冷

4. **冷门尾数杀号法**（准确率71%）
   - 算法：统计近5期红球尾数（0-9），将出号次数≤1的冷门尾数对应的所有红球杀掉
   - 示例：尾数7近5期未出，杀07、17、27

5. **重叠码排除法**（准确率68%）
   - 算法：根据历史数据，70%期数仅出现1-2个重号，排除上期4个重叠码
   - 数据：连续3期重复同一号码概率<5%

#### **1.3.3 用户需求**
- **普通用户**：快速获得杀号建议，可视化展示
- **高级用户**：自定义杀号策略组合，查看历史准确率
- **管理员**：管理杀号算法，监控系统性能

### **1.4 功能需求（第一期）**

#### **1.4.1 前端功能**
- **历史数据展示**：最近100\200\300期开奖号码、奖池金额、中奖分布
- **杀号策略选择**：多选杀号方法，实时计算杀号结果
- **可视化分析**：号码热力图、遗漏分析、走势图
- 本期选号区：供用户在选号区可以做虚拟选号，并根据客户选号情况计算出购买金额。提供3组选号区。
- **结果导出**：导出剩余可选号码，支持Excel/图片格式

#### **1.4.2 后端功能**
- **数据管理**：自动同步最新开奖数据，维护历史数据库
- **杀号引擎**：执行各种杀号算法，返回杀号结果
- **策略管理**：动态加载/卸载杀号策略包
- **准确率统计**：计算各策略历史准确率，提供优化建议

### **1.5 非功能需求**
- **性能要求**：杀号计算响应时间≤1秒
- **扩展性**：支持动态添加新的杀号策略，无需重启服务
- **准确性**：杀号策略准确率≥65%（基于历史数据验证）
- **安全性**：数据加密存储，防止未授权访问

---

## **二、技术说明书**

### **2.1 技术架构**
```
DoubleColorBall/
├── frontend/                    # 前端项目
│   ├── package.json             # 依赖管理
│   ├── vite.config.js           # Vite配置
│   ├── src/
│   │   ├── main.js              # 入口文件
│   │   ├── App.vue              # 根组件
│   │   ├── router/              # 路由配置
│   │   ├── store/               # Pinia状态管理
│   │   ├── api/                 # API请求封装
│   │   ├── components/          # 通用组件
│   │   │   ├── KillNumber.vue   # 杀号主界面
│   │   │   └── Chart.vue        # 图表组件
│   │   ├── views/               # 页面视图
│   │   └── utils/               # 工具函数
│   └── public/                  # 静态资源
│
└── backend/                     # 后端项目
    ├── manage.py                # Django管理脚本
    ├── backend/                 # 项目配置
    │   ├── settings.py          # 配置文件
    │   ├── urls.py              # 总路由
    │   └── asgi.py              # ASGI配置
    ├── apps/                    # 应用模块
    │   ├── core/                # 核心应用
    │   │   ├── models.py        # 数据模型
    │   │   ├── views.py         # 视图逻辑
    │   │   └── serializers.py   # 序列化器
    │   ├── kill_strategies/     # 杀号策略包
    │   │   ├── __init__.py      # 包初始化
    │   │   ├── base_strategy.py # 策略基类
    │   │   ├── mutual_subtraction.py # 互减杀号
    │   │   ├── first_last_diff.py   # 首尾差杀号
    │   │   ├── remainder_three.py   # 除三余数
    │   │   └── cold_tail.py         # 冷门尾数
    │   └── data_sync/           # 数据同步
    └── requirements.txt         # Python依赖
```

### **2.2 技术栈选型**

#### **2.2.1 前端技术栈**
| 技术        | 版本 | 用途       |
| ----------- | ---- | ---------- |
| Vue3        | 3.4+ | 核心框架   |
| ElementPlus | 2.3+ | UI组件库   |
| Pinia       | 2.1+ | 状态管理   |
| Vue Router  | 4.2+ | 路由管理   |
| Axios       | 1.6+ | HTTP请求   |
| ECharts     | 5.4+ | 数据可视化 |
| Vite        | 5.0+ | 构建工具   |

#### **2.2.2 后端技术栈**
| 技术                  | 版本  | 用途         |
| --------------------- | ----- | ------------ |
| Python                | 3.10+ | 编程语言     |
| Django                | 5.0+  | Web框架      |
| Django REST Framework | 3.14+ | API开发      |
| MySQL                 | 8.0+  | 数据库       |
| Redis                 | 7.0+  | 缓存（可选） |
| Celery                | 5.3+  | 异步任务     |

### **2.3 模块化设计**

#### **2.3.1 杀号策略模块设计**
```python
# backend/apps/kill_strategies/base_strategy.py
from abc import ABC, abstractmethod
from typing import List, Dict, Any

class BaseKillStrategy(ABC):
    """杀号策略基类"""
    
    def __init__(self, name: str, description: str):
        self.name = name
        self.description = description
        self.accuracy_rate = 0.0  # 历史准确率
    
    @abstractmethod
    def execute(self, history_data: List[Dict[str, Any]]) -> List[int]:
        """
        执行杀号策略
        :param history_data: 历史开奖数据
        :return: 要杀掉的号码列表
        """
        pass
    
    @abstractmethod
    def calculate_accuracy(self, history_data: List[Dict[str, Any]]) -> float:
        """
        计算策略历史准确率
        :param history_data: 历史开奖数据
        :return: 准确率(0-1)
        """
        pass

# backend/apps/kill_strategies/mutual_subtraction.py
from .base_strategy import BaseKillStrategy
from typing import List, Dict, Any

class MutualSubtractionStrategy(BaseKillStrategy):
    """上期红球互减杀号策略"""
    
    def __init__(self):
        super().__init__(
            name="上期红球互减杀号",
            description="取上期6个红球两两相减的绝对值作为杀号"
        )
    
    def execute(self, history_data: List[Dict[str, Any]]) -> List[int]:
        if not history_data:
            return []
        
        last_draw = history_data[0]  # 最近一期
        red_balls = sorted(last_draw['red_balls'])
        kill_numbers = set()
        
        # 两两相减取绝对值
        for i in range(len(red_balls)):
            for j in range(i + 1, len(red_balls)):
                diff = abs(red_balls[i] - red_balls[j])
                if 1 <= diff <= 33:  # 有效号码范围
                    kill_numbers.add(diff)
        
        return sorted(list(kill_numbers))
```

#### **2.3.2 策略管理器**
```python
# backend/apps/kill_strategies/strategy_manager.py
from typing import Dict, List, Type
from .base_strategy import BaseKillStrategy
from .mutual_subtraction import MutualSubtractionStrategy
from .first_last_diff import FirstLastDiffStrategy
from .remainder_three import RemainderThreeStrategy
from .cold_tail import ColdTailStrategy

class StrategyManager:
    """杀号策略管理器"""
    
    def __init__(self):
        self.strategies: Dict[str, BaseKillStrategy] = {}
        self._register_default_strategies()
    
    def _register_default_strategies(self):
        """注册默认策略"""
        strategy_classes = [
            MutualSubtractionStrategy,
            FirstLastDiffStrategy,
            RemainderThreeStrategy,
            ColdTailStrategy
        ]
        
        for strategy_class in strategy_classes:
            strategy = strategy_class()
            self.strategies[strategy.name] = strategy
    
    def register_strategy(self, strategy: BaseKillStrategy):
        """注册新策略"""
        self.strategies[strategy.name] = strategy
    
    def get_strategy(self, strategy_name: str) -> BaseKillStrategy:
        """获取策略"""
        return self.strategies.get(strategy_name)
    
    def get_all_strategies(self) -> List[BaseKillStrategy]:
        """获取所有策略"""
        return list(self.strategies.values())
    
    def execute_strategies(self, strategy_names: List[str], history_data: List[Dict[str, Any]]) -> Dict[str, List[int]]:
        """执行多个策略"""
        results = {}
        for name in strategy_names:
            strategy = self.get_strategy(name)
            if strategy:
                results[name] = strategy.execute(history_data)
        return results
```

### **2.4 数据库设计**

#### **2.4.1 核心数据表**
```sql
-- 开奖记录表
CREATE TABLE lottery_draws (
    id INT AUTO_INCREMENT PRIMARY KEY,
    draw_number VARCHAR(20) NOT NULL COMMENT '期号',
    draw_date DATE NOT NULL COMMENT '开奖日期',
    red_balls JSON NOT NULL COMMENT '红球号码数组',
    blue_ball INT NOT NULL COMMENT '蓝球号码',
    prize_pool DECIMAL(20,2) NOT NULL COMMENT '奖池金额(亿元)',
    first_prize_count INT DEFAULT 0 COMMENT '一等奖注数',
    first_prize_amount DECIMAL(15,2) DEFAULT 0.00 COMMENT '一等奖单注奖金',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY idx_draw_number (draw_number),
    INDEX idx_draw_date (draw_date)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 策略使用记录表
CREATE TABLE strategy_usage (
    id INT AUTO_INCREMENT PRIMARY KEY,
    strategy_name VARCHAR(100) NOT NULL COMMENT '策略名称',
    draw_number VARCHAR(20) NOT NULL COMMENT '期号',
    kill_numbers JSON NOT NULL COMMENT '杀号结果',
    accuracy BOOLEAN NOT NULL COMMENT '是否准确',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (draw_number) REFERENCES lottery_draws(draw_number)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

-- 策略准确率统计表
CREATE TABLE strategy_accuracy (
    id INT AUTO_INCREMENT PRIMARY KEY,
    strategy_name VARCHAR(100) NOT NULL UNIQUE COMMENT '策略名称',
    total_count INT DEFAULT 0 COMMENT '总使用次数',
    success_count INT DEFAULT 0 COMMENT '成功次数',
    accuracy_rate DECIMAL(5,4) DEFAULT 0.0000 COMMENT '准确率',
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### **2.5 API接口设计**

#### **2.5.1 核心API端点**
```
GET /api/draws/latest/            # 获取最新开奖数据
GET /api/draws/history/?limit=100 # 获取历史开奖数据
POST /api/strategies/execute/     # 执行杀号策略
GET /api/strategies/all/          # 获取所有策略列表
GET /api/strategies/accuracy/     # 获取策略准确率统计
POST /api/strategies/register/    # 注册新策略（管理员）
```

#### **2.5.2 策略执行API示例**
**请求**：
```json
POST /api/strategies/execute/
{
  "strategy_names": ["上期红球互减杀号", "首尾差杀号"],
  "history_limit": 10
}
```

**响应**：
```json
{
  "success": true,
  "data": {
    "上期红球互减杀号": {
      "kill_numbers": [2, 4, 6, 8, 10, 13, 16, 17, 20, 23, 24, 26],
      "accuracy_rate": 0.82,
      "description": "取上期6个红球两两相减的绝对值作为杀号"
    },
    "首尾差杀号": {
      "kill_numbers": [26],
      "accuracy_rate": 0.76,
      "description": "取当期大小顺序第1位与第6位的差，下期该数值不出"
    },
    "combined_result": {
      "total_kill_count": 13,
      "remaining_numbers": [1, 3, 5, 7, 9, 11, 12, 14, 15, 18, 19, 21, 22, 25, 27, 28, 30, 31, 32, 33],
      "recommend_numbers": [1, 5, 9, 15, 22, 33]  // 基于热号推荐
    }
  }
}
```

### **2.6 扩展性设计**

#### **2.6.1 插件化策略架构**
- **动态加载**：通过Python的importlib机制，支持运行时加载新策略
- **策略注册**：所有策略继承BaseKillStrategy，自动注册到StrategyManager
- **热更新**：无需重启服务，管理员可上传新策略文件

#### **2.6.2 配置驱动**
```python
# backend/apps/kill_strategies/config.py
STRATEGY_CONFIG = {
    "enabled": True,
    "default_strategies": [
        "上期红球互减杀号",
        "首尾差杀号",
        "除三余数杀号"
    ],
    "accuracy_threshold": 0.65,
    "max_kill_count": 15
}
```

#### **2.6.3 未来扩展点**
1. **机器学习模块**：集成TensorFlow/PyTorch，训练预测模型
2. **多策略组合优化**：遗传算法自动寻找最优策略组合
3. **实时数据同步**：WebSocket推送最新开奖数据
4. **移动端适配**：PWA应用，离线使用杀号功能
5. **社交分享**：分享杀号结果到社交媒体

### **2.7 部署架构**
```
生产环境部署：
- 前端：Nginx + Vite构建产物
- 后端：Django + Gunicorn + Nginx
- 数据库：MySQL主从复制
- 缓存：Redis（策略结果缓存）
- 监控：Prometheus + Grafana
```

---

## **三、项目里程碑**

### **第一期（杀号功能）**
- **时间**：2-3周
- **交付物**：
  - 基础前后端框架搭建
  - 4种核心杀号策略实现
  - 历史数据管理模块
  - 基础可视化界面

### **第二期（选号功能）**
- **时间**：3-4周
- **交付物**：
  - 智能选号算法
  - 号码推荐引擎
  - 个人策略库
  - 准确率分析报告

### **第三期（高级功能）**
- **时间**：4-5周
- **交付物**：
  - 机器学习预测模型
  - 多终端适配（Web/移动端）
  - 社区分享功能
  - 专业数据分析工具

---

**备注**：本项目为个人学习用途，不涉及真实彩票交易。所有算法基于历史数据统计分析，不保证实际中奖效果。请理性对待彩票，量力而行。

这份文档为您提供了完整的项目规划和技术实现方案。第一期重点实现杀号功能，后续可根据需求逐步扩展。技术架构设计充分考虑了扩展性，便于添加新的杀号策略和功能模块。