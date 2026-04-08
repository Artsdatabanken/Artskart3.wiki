Annen dokumentasjon
-------------------

[Konfigurering](CONFIGURATION)

[Endringslogg](CONFIGURATION)

### fiks problemer

#### fiks dobbeltrader pr node
Trolig opstått fordi flere importjobber har gått på samme tidspunkt.
Ikke mye å gjøre enn og slette å importere på nytt:
```SQL
-- Index
 Delete top(1000000) FROM [dbo].[MediaFile] where Observation_Id is null
 --repeter , det varca 5 500 000 av disse

delete from LocationAreas where LocationId in (select l.Id from [dbo].[Location] l where not exists (select id from Observation o where o.LocationId = l.Id))
delete FROM [dbo].[Location] where not exists (select id from Observation o where o.LocationId = [Location].Id)

declare @node int = 40
/****** Script for SelectTopNRows command from SSMS  ******/
drop table temp_delete
drop table temp_delete2
SELECT [ProxyId], count(*) as antall into temp_delete
      
  FROM [dbo].[Observation] where NodeId = @node
  group by ProxyId
  having count(*) > 1

select o.Id into temp_delete2 from Observation o where o.ProxyId in (select ProxyId from temp_delete) and o.NodeId = @node

delete from ObservationDetails where Id in (select Id from temp_delete2)
delete from ObservationBehaviors where ObservationId in (select Id from temp_delete2)
delete from ObservationTags where ObservationId in (select Id from temp_delete2)
delete from ObservationTaxons where ObservationId in (select Id from temp_delete2)
delete from MediaFile where Observation_Id in (select Id from temp_delete2)
delete from ObservationLink where ObservationId in (select Id from temp_delete2)
delete from Observation where Id in (select Id from temp_delete2)

drop table temp_delete
drop table temp_delete2

```

#### First build fails: try installing SlowCheetah as an extension, not a nuget package. Then close and restart VS