Для каждого расширения необходимо зарегистрировать его в системе. Делается это путем добавления строк с тегами XML в файл ExtensionsRegistry.xml.
Выглядит это так:
<Item HRID="TempExt" Guid="3e344bcc-e558-4cf3-af84-45f499475b97">
    <Path>D:\TempExt\Build</Path>
    <Status>0</Status>
    <VaultGuid></VaultGuid>
    <CreatedBy>CircuitCraftLab</CreatedBy>
    <CategoryGuid>793A1F67-0B22-4E01-A5DE-3176A1E8C60D</CategoryGuid>
    <CategoryName></CategoryName>
    <ReadMe></ReadMe>
    <Help></Help>
    <Requirements></Requirements>
    <Title>TempExt</Title>
    <ShortDescription>ShortDescription</ShortDescription>
    <LongDescription>ShortDescription</LongDescription>
    <SmallImage></SmallImage>
    <LargeImage></LargeImage>
    <Version>1.0.0.1</Version>
    <VersionGuid>3e344bcc-e558-4cf3-af84-45f499475b97</VersionGuid>
    <ReleasedDate>45370</ReleasedDate>
    <ReleaseNotes>ReleaseNotes</ReleaseNotes>
    <DateInstalled>0</DateInstalled>
    <PlatformVersions>
      <DXP BuildNumber="1.0.6.0"/>
      <EDP BuildNumber="10.0.6.0"/>
      <MaxDXP BuildNumber="0.0.0.0"/>
      <MaxEDP BuildNumber="0.0.0.0"/>
    </PlatformVersions>
  </Item>

Разберем построчно что означают теги и на что влияет их содержимое.

**<Item HRID="TempExt" Guid="3e344bcc-e558-4cf3-af84-45f499475b97">** - HRID означает название дополнения регистрируемое в программе. Guid это уникальный идентификатор дополнения. Guid должен быть у каждого дополнения свой.

**<Path>D:\TempExt\Build</path>** - это путь по которому будет располагаться собранное и готовое для запуска дополнение. Физическое расположение папки с собранным дополнением не принципиально, однако, путь к нему должен быть полным.

**<Status>0</Status>** - неизвестно на что влияет. При изменении числа нет заметных изменений ни в поведении, ни в отображении в менеджере дополнений. Править не обязательно.

**<VaultGuid></VaultGuid>** - по идее это должен быть Guid для регистрации на серевере управляемых данных, но точной информации нет. Править не обязательно.

**<CreatedBy>CircuitCraftLab</CreatedBy>** - имя издателя дополнения. Заполнять не обязательно, но еcли заполнить, то будет отображаться в менеджере дополнений.

**<CategoryGuid>793A1F67-0B22-4E01-A5DE-3176A1E8C60D</CategoryGuid>** - Guid который влияет на расположение дополнения в списке менеджера дополнений. Заполнять не обязательно, но еcли заполнить, то будет отображаться в менеджере дополнений.

**<CategoryName></CategoryName>** - нет понимания назначения. Править не обязательно.

**<ReadMe>ReadMe</ReadMe>** - ни на что не влияет. Править не обязательно.

**<Help></Help>** - ни на что не влияет. Править не обязательно.

**<Requirements></Requirements>** - ни на что не влияет. Править не обязательно.

**<Title>TempExt</Title>** - имя дополнения. Заполнять обязательно, так же будет отображаться в менеджере дополнений.

**<ShortDescription>ShortDescription</ShortDescription>** - короткое описание дополнения. Править не обязательно.

**<LongDescription>ShortDescription</LongDescription>** - полное описание дополнения. Заполнять не обязательно, но еcли заполнить, то будет отображаться в менеджере дополнений.

**<SmallImage></SmallImage>** - указывает на расположение маленькой иконки приложения. Править не обязательно, для отображения в менеджере дополнений можно добавить иконку в корневую папку дополнения с именем .SmallImage.png. 

**<LargeImage></LargeImage>** - указывает на расположение большой иконки приложения. Править не обязательно, для отображения в менеджере дополнений можно добавить иконку в корневую папку дополнения с именем .LargeImage.png.

**<Version>1.0.0.1</Version>** - указывает на версию сборки. Заполнять обязательно, так же будет отображаться в менеджере дополнений.

**<VersionGuid>3e344bcc-e558-4cf3-af84-45f499475b97</VersionGuid>** - Guid, на что влияет не совсем понятно, но должен совпадать с Guid из первой строки.

**<ReleasedDate>45370</ReleasedDate>** - дата релиза сборки. Дата считается в днях от 31 декабря 1899года. Заполнять обязательно, так же будет отображаться в менеджере дополнений.

**<ReleaseNotes>ReleaseNotes</ReleaseNotes>** - описание самого дополнения. Типа, "что делалось", "как работает" и "чем отличается от предыдущей версии". Заполнять не обязательно, но еcли заполнить, то будет отображаться в менеджере дополнений.

**<DateInstalled>0</DateInstalled>** - дата установки дополнения. Править не обязательно.

**<PlatformVersions></PlatformVersions>** - версии платформы для запуска. Оставлять без изменений. Будет работать с версии AD 18.0 и поздних.