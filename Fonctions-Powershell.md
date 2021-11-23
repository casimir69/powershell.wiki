# Lister les utilisateurs locké dans les événements "Security"
Get-EventLog -LogName Security | ?{$_.message -like "*locked*USERNAME*"} | fl -property *
