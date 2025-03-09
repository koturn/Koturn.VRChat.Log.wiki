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
