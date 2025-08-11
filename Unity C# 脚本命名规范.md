# Unity C# 脚本命名规范

良好的脚本命名规范能提升代码可读性、维护效率和协作体验，特别适用于 Unity 项目。

---

## ✅ 基本规则

| 规则                         | 示例                          | 说明                                  |
|------------------------------|-------------------------------|---------------------------------------|
| 每个脚本名必须与类名相同     | `PlayerController.cs` 中是 `public class PlayerController` | Unity 必须这样才能正确挂载脚本组件 |
| 使用 PascalCase（帕斯卡命名）| `GameManager`, `UIController` | 每个单词首字母大写                   |
| 避免下划线、空格、特殊字符   | ✅ `LevelSystem`<br>❌ `level_system`, `level system` | 与 Unity 风格一致                   |
| 类名前不要加冗余前缀         | ✅ `EnemySpawner`<br>❌ `CEnemySpawner` | 不用 `C` 开头，避免 C++ 习惯带入    |
| 一个文件只写一个类（public）| `InventoryManager.cs`         | 保持结构清晰                         |

---

## ✅ 常见命名后缀说明

| 后缀            | 用途说明                                   | 示例                          |
|------------------|--------------------------------------------|-------------------------------|
| `Manager`        | 管理类，控制多个对象、资源或状态           | `GameManager`, `UIManager`    |
| `Controller`     | 控制类，单个物体行为（如角色）             | `PlayerController`, `CameraController` |
| `System`         | 较复杂的子系统逻辑                         | `SaveSystem`, `AudioSystem`   |
| `Data` / `Info`  | 数据结构类，存储信息                       | `PlayerData`, `ItemInfo`      |
| `Config`         | 配置类，静态或 ScriptableObject 数据       | `EnemyConfig`, `LevelConfig`  |
| `UI` / `View`    | UI 控件类                                  | `InventoryUI`, `HealthBarView`|
| `Spawner`        | 生成器类（生成怪物/物体）                  | `EnemySpawner`, `ItemSpawner` |
| `Helper` / `Util`| 工具类，通常为静态方法                     | `MathHelper`, `InputUtil`     |
| `EventArgs`      | 自定义事件参数类                           | `ItemCollectedEventArgs`      |

---

## ✅ 文件夹结构建议

```text
/Scripts
    /Managers          // 管理类
        GameManager.cs
        AudioManager.cs
    /Controllers       // 控制器
        PlayerController.cs
        CameraController.cs
    /Systems           // 子系统
        SaveSystem.cs
        BuffSystem.cs
    /UI
        MainMenuUI.cs
        InventoryUI.cs
    /Data
        PlayerData.cs
        EnemyInfo.cs
