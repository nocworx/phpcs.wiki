### Location
Yes, they need to live in the proper module. A trait may be used by things in other modules which only indicates a dependency between the two modules and should indicate that the module exists to provide functionality to others.

### Naming

Item | Type | Example
-----|-----|-----
Class | noun | "is a `noun`" (Book, User)
Interface | noun* | "is a `noun`" (Book, User)
Interface | adjective | "is a `adjective` item" (Consumable)
Trait | phrase using 3rd person present simple tense | "it `has this`" (HasBattery), "it `is like this`" (IsConsumable), "it `does this`" (SpeaksFrench)
###### * preferred type, where applicable


Today, using those guidelines, I would name our current traits as follows:
```
NocWorx\Orm\ConfigurationJson        => NocWorx\Core\HasConfigurationJson
NocWorx\Ctrl\DataGraphable           => NocWorx\Request\AcceptsChart
NocWorx\Ctrl\BandwidthGraphable      => NocWorx\Request\AcceptsGraph
NocWorx\Ctrl\DateRange               => NocWorx\Request\HasDateRange
NocWorx\App\GitRepo                  => NocWorx\Git\HasRepo
NocWorx\Ctrl\GitRepoable             => NocWorx\Git\Request\HasRepo
NocWorx_Operating_System_Installable => NocWorx\OperatingSystem\IsInstallable
NocWorx_User_Authentication          => NocWorx\User\HasPassword
```