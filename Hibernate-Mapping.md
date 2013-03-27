## branch: master (only xml mapping)
Currently, _hibernate.cfg.xml_ is ignored.

All mapping is done via bean **sessionFactory** specified in _persistence.xml_ ( _WEB-INF_ folder). It takes entire _cz.kiv.zcu.eegdatabase.data.pojo_ **resource** package and uses hibernate config files from there.

## branch: accesscontrol (both xml and annotations mapping)
All mapping is done via bean **sessionFactory** specified in _persistence.xml_ ( _WEB-INF_ folder). It takes entire _cz.kiv.zcu.eegdatabase.data.pojo_ **resource** package and uses hibernate config files from there.

PLUS it loads _hibernate.cfg.xml_ file which contains **<mapping class=""/>** references to classes mapped by annotations.

The Oracle database needs to contain HIBERNATE_SEQUENCE sequence (for ID generators) for annotation mapping. Can be replaced by custom sequences, even by unique sequence for each entity. Yet it seems unnecessary atm. Therefore only HIBERNATE_SEQUENCE has been created in the accesscontrol dev. database.

**NOTE: This is only a temporary solution, sooner or later all mapping should be dona via annotations!**

**NOTE2: This will be merged into the _master_ branch at the end of the _accesscontrol_ development.**