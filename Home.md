Welcome to the personal wiki!
import sys
from PyQt4 import QtGui
import os,re
import json
import subprocess


class MainWindow(QtGui.QWidget):
    
    def __init__(self):
        super(MainWindow, self).__init__()
        self.initUI()
        
    def initUI(self):
        self.config_data = self.getConfigData()#['projects']['1001']
        self.project_data = None
        self.projects = self.config_data['projects'].keys()
        self.projects.insert(0, 'select')
        # shots = self.getShots()
        grid = QtGui.QGridLayout()
        self.project_list = QtGui.QComboBox()
        self.project_list.addItems(self.projects)
        self.episode_list = QtGui.QComboBox()
        # episode_list.addItems(os.listdir(s
        # elf.constructPath('EPI_PATH')))
        self.key_shot_list = QtGui.QListWidget()
        self.target_shot_list = QtGui.QListWidget()
        submit_btn = QtGui.QPushButton('Transfer')
        self.target_shot_list.setSelectionMode(QtGui.QAbstractItemView.ExtendedSelection)
        grid.setSpacing(10)

        grid.addWidget(self.project_list, 0, 0)
        grid.addWidget(self.episode_list, 0, 1)
        grid.addWidget(self.key_shot_list, 1, 0)
        grid.addWidget(self.target_shot_list, 1, 1)
        grid.addWidget(submit_btn, 2,0,1,2)

        self.setLayout(grid)
        self.setGeometry(300, 300, 650, 500)
        self.setWindowTitle('Key-Light Cache Transfer')

        self.project_list.currentIndexChanged.connect(self.onProjectSelect)
        submit_btn.clicked.connect(self.initiateTransfer)

        self.show()

    def onProjectSelect(self):
        self.episode_list.clear()
        self.key_shot_list.clear()
        self.target_shot_list.clear()
        project = str(self.project_list.currentText())
        if project != 'select':
            self.project_data = self.config_data['projects'][project]
            #self.construct_path = []
            episodes = os.listdir(self.constructPath('EPI_PATH'))
            episodes.insert(0, 'select')
            self.episode_list.addItems(episodes)
            self.episode_list.currentIndexChanged.connect(self.onEpisodeSelect)

    def onEpisodeSelect(self):
        self.key_shot_list.clear()
        self.target_shot_list.clear()
        episode = str(self.episode_list.currentText())
        if episode != 'select':
            shots = os.listdir(self.constructPath('SHOT_PATH').replace('EPISODE', episode))
            self.shot_path=self.constructPath('SHOT_PATH').replace('EPISODE', episode)
            #print self.shot_path
            #Filtering shots
            shots=list(filter(lambda x: re.search('^(sh)|(sc)',x,re.I), shots))
            self.key_shot_list.addItems(shots)
            self.target_shot_list.addItems(shots)

    def getConfigData(self):
        config_path = os.path.join(os.path.dirname(os.path.abspath(__file__)), 'config.json')
        with open(config_path) as data_file:
            data = json.load(data_file)

        return data

    def getShots(self):
        self.construct_path = []
        path_test = self.constructPath('EPI_PATH')
        print path_test.replace(self.config_data['SERVER_PATH'], self.config_data['MAP_DRIVE'])

    def constructPath(self, path_type):
        self.construct_path = []
        config_value = self.project_data[path_type]
        for x in config_value.split('/'):
            if x in self.project_data:
                self.constructPath(x)
            else:
                if x:
                    self.construct_path.append(x)
        return ('//%s' % '/'.join(self.construct_path)).replace(self.project_data['SERVER_PATH'],
                                                              self.project_data['MAP_DRIVE'])

    def initiateTransfer(self):
        if self.key_shot_list and self.target_shot_list:
            #TODO:get all the shots of target and key lists
            key_shot = self.key_shot_list.currentItem().text()
            items = self.target_shot_list.selectedItems()
            target_shot_list=[]
            target_shot_with_frames={}
            for i in list(items):
                target_shot_list.append(str(i.text()))
            print self.shot_path+'/'+key_shot
            key_shot_path=''
            for e in os.listdir(self.shot_path+'/'+key_shot):
                if e.endswith('.ma') and os.path.isfile(self.shot_path+'/'+key_shot+'/'+e) and re.search('_cl01_v000',e,re.I):
                    key_shot_path=str(self.shot_path+'/'+key_shot+'/'+e)
                    
            if key_shot_path:
                if key_shot in target_shot_list:
                    target_shot_list.remove(key_shot)
                key_target = key_shot_path+'$'+','.join(target_shot_list)
                for sht in target_shot_list:
                    if sht!=key_shot:
                        for e in os.listdir(self.shot_path+'/'+sht):
                            if e.endswith('.ma') and os.path.isfile(self.shot_path+'/'+sht+'/'+e) and re.search('_cl01_v000',e,re.I):
                                target_shot_path=str(self.shot_path+'/'+sht)
                                fd=open(target_shot_path+'/'+e)
                                lines=fd.readlines()
                                fd.close()
                                self.chars=[]
                                self.props=[]
                                for l in lines:
                                    if re.search('"[a-z](:)/*/*',l,re.I) and re.search('file -r -ns ',l,re.I):
                                        reference=l.split('"')[-2]
                                        if reference.endswith('.ma') and re.search('/char/',l,re.I):
                                            #if reference not in self.chars:
                                            self.chars.append(reference)
                                        if reference.endswith('.ma') and re.search('/prop/',l,re.I):
                                            self.props.append(reference)
                                    target_shot_with_frames['chars']=self.chars
                                    target_shot_with_frames['props']=self.props
                                    if re.search('playbackOptions -min',l,re.I):
                                        stfrm = l.split('playbackOptions -min ')[1].split(' -max')[0].strip()
                                        endfrm = l.split('-max ')[1].split(' -ast')[0].strip()
                                        target_shot_with_frames['frames']=[stfrm,endfrm]
                                if target_shot_with_frames:
                                    fp=open(target_shot_path+'/cache_info.json', 'w')#.replace('N:/','C:/')
                                    #fp=open(target_shot_path+'/cache_info.json', 'w')
                                    json.dump(target_shot_with_frames, fp)
                                    fp.close()
                mayapath='C:/Program Files/Autodesk/Maya2015/bin/maya.exe'
                mayapath1='C:/Program Files (x86)/Autodesk/Maya2015/bin/maya.exe'
                if os.path.exists(mayapath):
                    print '--',mayapath
                    cmd = mayapath+ " -command \"python(\\\"from Cache_Transfer import Cache_Transfer\\\");python(\\\"Cache_Transfer().doProcess('"+key_target+"')\\\");\""
                else:
                    cmd = mayapath1+ " -command \"python(\\\"from Cache_Transfer import Cache_Transfer\\\");python(\\\"Cache_Transfer().doProcess('"+key_target+"')\\\");\""
                    
                try:
                    retval=subprocess.call(cmd,0,None,None,None,None)
                except:
                    print os.sys.exc_info(),"Maya Opening Problem"
            #TODO:remove all the references from the key shot/current shot
            
            #TODO:get cache files based on target shot
            
            #TODO:Refer all the lighting assets based on cache asset list
            
            #TODO:import cache for the reffered assets
            
            #TODO:save file with target shot number
            
            pass

def main():

    app = QtGui.QApplication(sys.argv)
    ex = MainWindow()
    sys.exit(app.exec_())


if __name__ == '__main__':
    main()