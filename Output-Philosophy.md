```
NoahMPDriverModule: call output%WriteOutputNoahMP
  IOModule: call DefineNoahMP
    GenericIO: call Define1dReal/Define2dReal/Define1dInt
      Netcdf: call netcdf library functions
  IOModule: call WriteNoahMP
    GenericIO: call Write1dReal/Write2dReal/Write1dInt
      Netcdf: call netcdf library functions`
```
```
NoahMPDriverModule: call output%WriteDailyMeanNoahMP
  IOModule: call DailyMeanNoahMP
    OutputMean: call accumulate
  if (end_of_day)
    IOModule: call DefineNoahMP
      GenericIO: call Define1dReal/Define2dReal/Define1dInt
        Netcdf: call netcdf library functions
    IOModule: call WriteNoahMP
      GenericIO: call Write1dReal/Write2dReal/Write1dInt
        Netcdf: call netcdf library functions
  end if
```  
```  
NoahMPDriverModule: call output%WriteMonthlyMeanNoahMP
  IOModule: call MonthlyMeanNoahMP
    OutputMean: call accumulate
  if (end_of_month)
    IOModule: call DefineNoahMP
      GenericIO: call Define1dReal/Define2dReal/Define1dInt
        Netcdf: call netcdf library functions
    IOModule: call WriteNoahMP
      GenericIO: call Write1dReal/Write2dReal/Write1dInt
        Netcdf: call netcdf library functions
  end if
```  
```  
NoahMPDriverModule: call output%WriteDiurnalNoahMP
  IOModule: call DiurnalNoahMP
    OutputMean: call accumulate
  if (end_of_month)
    IOModule: call DefineNoahMP
      GenericIO: call Define1dReal/Define2dReal/Define1dInt
        Netcdf: call netcdf library functions
    IOModule: call WriteNoahMP
      GenericIO: call Write1dReal/Write2dReal/Write1dInt
        Netcdf: call netcdf library functions
  end if
```  
```
NoahMPDriverModule: call output%WriteSolarNoonNoahMP
NoahMPDriverModule: call output%WriteRestartNoahMP
```
