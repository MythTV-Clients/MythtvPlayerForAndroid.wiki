### DB Browse Progam
Put this script in a directory that exists in an existing $PATH and
make it executable. Choose any filename, for example dav.py (dump
and browse python script.)
``` python
#!/usr/bin/env python

# DAV.PY (Dump And View)
# Capture a copy of an Android device's MythTV.  Choose to view it with either
# sqlitebrowser (GUI) or sqlite3 (CLI.)

import os,subprocess,sys,tempfile,zlib

def cleanupAndExit(exitcode):
    if exitcode > 0:
        print '\nAborting run.\n'
    if os.path.isfile(backupFile):
        os.remove(backupFile)
    if os.path.isfile(tarFile):
        os.remove(tarFile)
    sys.exit(exitcode)

try:
   backupFile = tempfile.NamedTemporaryFile(prefix='db-', suffix='.ab' ).name
   tarFile    = tempfile.NamedTemporaryFile(prefix='db-', suffix='.tar').name
except:
    print 'Unable to create temporary files.'
    cleanupAndExit(1)

while True:
    try:
        answer = raw_input('\nSelect SQL tool, GUI = g, CLI = c: ')
    except (EOFError, KeyboardInterrupt):
        cleanupAndExit(0)
    if answer == 'g':
        sqlToolSelection = 'sqlitebrowser'
        break
    if answer == 'c':
        sqlToolSelection = 'sqlite3'
        break
    print 'Type: control-c or control-d to abort\n'

adbCommand    = 'adb backup -f ' + backupFile + ' -noapk org.mythtv.android'
extractFile   = 'apps/org.mythtv.android/db/mythtvdb'
tarCommand    = 'tar --extract --file=' + tarFile + ' ' + extractFile
viewCommand   = sqlToolSelection + ' ' + extractFile
workDirectory = '/tmp'

os.chdir(workDirectory)

print '\nThe Android DB will be saved in {0}/{1}.\n' \
    .format(workDirectory, extractFile)

#  Create the backup...
try:
    p = subprocess.Popen(adbCommand, stdout=subprocess.PIPE, shell=True)
    p.communicate()
except KeyboardInterrupt:
    pass

if p.returncode != 0:
    print '\n{0} failed, return code = {1}.\n' \
        .format(adbCommand, p.returncode)
    cleanupAndExit(p.returncode)

# Skip 24 bytes and decompress...
f = open(backupFile, 'rb')
f.seek(24)
body = f.read()
decompressed = zlib.decompress(body)
f = open(tarFile, 'wb')
f.write(decompressed)
f.close()

# Extract only the DB file...
p = subprocess.Popen(tarCommand, stdout=subprocess.PIPE, shell=True)
p.communicate()

if p.returncode != 0:
    print '\n{0} failed, return code = {1}.\n' \
        .format(tarCommand, p.returncode)
    cleanupAndExit(p.returncode)

# Use the chosen SQL tool to look at the DB...
try:
    p = subprocess.Popen(viewCommand, shell=True)
    p.communicate()
except KeyboardInterrupt:
    pass

cleanupAndExit(p.returncode)
```