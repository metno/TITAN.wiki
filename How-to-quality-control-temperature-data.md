!!!Page Under Construction!!!
=============================

SCT Station-by-station
----------------------

`
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 --prio.buddy 100,1,10,10,1 --eps2.sct 1,0.2,0.5,0.5,0.2 --thr.sct 5,7,6,6,7 --min.corep 1,0.4,0.8,0.8,0.4 --mean.corep 1.5,0.5,1,1,0.5 --max.corep 2,0.6,1.1,1.1,0.7 -v --debug --config.file test/test_temperature_01.cfg --dqc_inbox_only
  `

SCT over subdomains
-------------------

`
  ./titan.R test/privateObs_20180326T08Z.txt ~/data/out.txt --input.files test/kdvh_Norway_wmo_2018032608.txt,test/kdvh_Norway_nowmo_nomet_2018032608.txt,test/kdvh_Norway_nowmo_met_2018032608.txt,test/smhi_Sweden_2018032608.txt -c --varname.elev elev,z,z,z,z --varname.value TA,TA,TA,TA,TA --prid 9,1,2,6,4 -v
  `