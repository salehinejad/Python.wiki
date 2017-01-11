Welcome to the Python wiki!


Time
import time
import datetime
import pytz
import iso8601
from dateutil.relativedelta import *

import numpy as np
a = '2017-01-11T10:08:49.823-0500'
# b = np.datetime64(a, utc=True)
# print datetime.a(timezone('UTC'))
# from dateutil.relativedelta import *

e = datetime.datetime.now(pytz.timezone('US/Eastern'))
f = iso8601.parse_date(a)
print f
print e
# print datetime.datetime(a)
print abs(relativedelta(f,e).hours*60+relativedelta(f,e).minutes)