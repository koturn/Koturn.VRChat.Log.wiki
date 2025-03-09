## Class Overview

```mermaid
classDiagram
  class IVRCCoreLogEvent { &lt;&lt;interface&gt;&gt; }
  class IVRCExLogEvent { &lt;&lt;interface&gt;&gt; }

  class VRCLogReader

  class VRCBaseLogParser { &lt;&lt;abstract&gt;&gt; }

  class VRCCoreLogParser { &lt;&lt;abstract&gt;&gt; }
  class VRCCoreExLogParser { &lt;&lt;abstract&gt;&gt; }

  class VRCLogParser
  class VRCExLogParser

  class VRCBaseLogWatcher { &lt;&lt;abstract&gt;&gt; }
  class VRCLogWatcher
  class VRCExLogWatcher
  class VRCWatcherLogParser
  class VRCWatcherExLogParser

  VRCBaseLogParser --> VRCLogReader

  VRCCoreLogParser --|> VRCBaseLogParser
  VRCCoreExLogParser --|> VRCCoreLogParser

  VRCLogParser --|> VRCCoreLogParser
  VRCLogParser ..|> IVRCCoreLogEvent
  VRCExLogParser --|> VRCCoreExLogParser
  VRCExLogParser ..|> IVRCCoreLogEvent
  VRCExLogParser ..|> IVRCExLogEvent

  VRCLogWatcher --|> VRCBaseLogWatcher
  VRCLogWatcher ..|> IVRCCoreLogEvent
  VRCExLogWatcher --|> VRCLogWatcher
  VRCExLogWatcher ..|> IVRCCoreLogEvent
  VRCExLogWatcher ..|> IVRCExLogEvent
  VRCWatcherLogParser --|> VRCCoreLogParser
  VRCWatcherExLogParser --|> VRCCoreExLogParser

  VRCWatcherLogParser --o VRCLogWatcher : Inner Class
  VRCWatcherExLogParser --o VRCExLogWatcher : Inner Class

  click IVRCCoreLogEvent href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/IVRCCoreLogEvent.cs"
  click IVRCExLogEvent href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/IVRCExLogEvent.cs"

  click VRCLogReader href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCLogReader.cs"

  click VRCBaseLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCBaseLogParser.cs"

  click VRCCoreLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCCoreLogParser.cs"
  click VRCCoreExLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCCoreExLogParser.cs"

  click VRCLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCLogParser.cs"
  click VRCExLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCExLogParser.cs"

  click VRCBaseLogWatcher href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCBaseLogWatcher.cs"
  click VRCLogWatcher href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCLogWatcher.cs"
  click VRCExLogWatcher href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCExLogWatcher.cs"

  click VRCWatcherLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCLogWatcher.cs"
  click VRCWatcherExLogParser href "https://github.com/koturn/Koturn.VRChat.Log/blob/main/Koturn.VRChat.Log/VRCExLogWatcher.cs"
```

## VRChat log file

### Log file directory

You can find VRChat application log in `%APPDATA%\..\LocalLow\VRChat\VRChat\` (`%UserProfile%\AppData\LocalLow\VRChat\VRChat\`).

In C#, followeing code equivalent to VRChat log directory.

```cs
var vrchatLogDirPath = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData) + "Low", "VRChat", "VRChat");
```

### Log file name format

An example log file name is `output_log_2025-02-20_22-34-58.txt`.
The wildcards that match the aforementioned file name are listed in the table below.
These wildcards can be used for `Directory.GetFiles` and `FileSystemWatcher`.

| Wildcard | Remarks |
|-|-|
| `output_log_*.txt` | A rough wildcard that matches the aforementioned file name |
| `output_log_????-??-??_??-??-??.txt` | The wildcard that takes into account the number of characters in the timestamp portion of the aforementioned file name |
