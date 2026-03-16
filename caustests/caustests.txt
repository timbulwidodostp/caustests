# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Granger Causality Tests Toda Yamamoto (1995) Use caustests With (In) R Software
install.packages("caustests")
library("caustests")
# Estimation Granger Causality Tests Toda Yamamoto (1995) Use caustests With (In) R Software
caustests = read.csv("https://raw.githubusercontent.com/timbulwidodostp/caustests/main/caustests/caustests.csv",sep = ";")
caustests <- caustests(caustests, test = 1, nboot = 199)
caustests
# Granger Causality Tests Toda Yamamoto (1995) Use caustests With (In) R Software
# Olah Data Semarang
# WhatsApp : +6285227746673
# IG : @olahdatasemarang_
# Finished