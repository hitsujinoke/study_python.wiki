```Python

import configparser
import sys

import pandas as pd
from PyQt5.QtWidgets import (QApplication, QHBoxLayout, QPushButton,
                             QTableWidget, QTableWidgetItem, QVBoxLayout,
                             QWidget)
from PyQt5.QtCore import Qt


def read_config(fname):
    cfg = configparser.ConfigParser()
    cfg.read(fname)
    return cfg


class MemoryMapTableWidget(QWidget):
    def __init__(self, cfg=None, parent=None):
        super().__init__(parent)

        if cfg is None:
            self.cfg = read_config('./config.ini')
        else:
            self.cfg = cfg
        self.max_column = int(self.cfg['TABLE']['max_column'])
        self.max_row = int(self.cfg['TABLE']['max_row'])

        self.dtypes = self.dtype_section_to_dict(self.cfg['DATA TYPE'])

        self.tablewidget = QTableWidget(self.max_row, self.max_column)

        horizontalHeaderLabels = (f'{i:X}' for i in range(self.max_column))
        self.tablewidget.setHorizontalHeaderLabels(horizontalHeaderLabels)
        verticalHeaderLabels = (f'{i:02X}0' for i in range(self.max_row))
        self.tablewidget.setVerticalHeaderLabels(verticalHeaderLabels)

        self.tablewidget.resizeColumnsToContents()
        self.tablewidget.resizeRowsToContents()

        for(i, j), d in self.dtypes.items():
            n = d['nbytes']
            if isinstance(n, int):
                if n > 1:
                    self.tablewidget.setSpan(i, j, 1, d['nbytes'])
                elif n == 1:
                    pass
                else:
                    raise ValueError

        layout = QHBoxLayout()
        layout.addWidget(self.tablewidget)
        self.setLayout(layout)
        self.setWindowTitle('MemoryMap')

    @staticmethod
    def dtype_section_to_dict(dtype_section):
        dtypes = dict()
        for k, i in dtype_section.items():
            params = dict()
            key = (int(k[:3], 16), int(k[3], 16))
            items = i.split(',')
            try:
                params['nbytes'] = int(items[0])
            except ValueError:
                params['nbytes'] = items[0]
            params['dtype'] = items[1].strip()
            params['name'] = items[2].strip()

            dtypes[key] = params
        return dtypes

    def set_data(self, data):
        for i, n in enumerate(data):
            for j, m in enumerate(n):
                item = QTableWidgetItem(str(m))
                item.setTextAlignment(Qt.AlignCenter)
                self.tablewidget.setItem(i, j, item)
        # self.tablewidget.resizeColumnsToContents()
        # self.tablewidget.resizeRowsToContents()


class MemoMapWindow(QWidget):
    def __init__(self, parent=None):
        super().__init__(parent)

        self.cfg = read_config('./config.ini')
        self.initUI()

    def initUI(self):
        self.readBtn = QPushButton('READ')
        self.writeBtn = QPushButton('WRITE')
        self.saveBtn = QPushButton('SAVE')
        self.clearBtn = QPushButton('CLEAR')
        self.readBtn.clicked.connect(self.read)
        self.writeBtn.clicked.connect(self.write)
        self.saveBtn.clicked.connect(self.save)
        self.clearBtn.clicked.connect(self.clear)

        self.memomaptable = MemoryMapTableWidget(self.cfg)

        btnLayout = QVBoxLayout()
        btnLayout.addWidget(self.readBtn)
        btnLayout.addWidget(self.writeBtn)
        btnLayout.addWidget(self.saveBtn)
        btnLayout.addWidget(self.clearBtn)
        btnLayout.addStretch(1)

        layout = QHBoxLayout()
        layout.addLayout(btnLayout)
        layout.addWidget(self.memomaptable)

        self.setLayout(layout)
        self.setWindowTitle('MemoryMap')

    def read(self):
        data = [[f'FF' for j in range(self.memomaptable.max_column)]
                for i in range(self.memomaptable.max_row)]

        # columns = [f'{i:X}' for i in range(self.memomaptable.max_column)]
        # index = [f'{i:02X}0' for i in range(self.memomaptable.max_row)]

        # mmap = pd.DataFrame(data, index=index, columns=columns)

        for (i, j), d in self.memomaptable.dtypes.items():
            n = d['nbytes']
            dtype = d['dtype']
            if isinstance(n, int):
                if n > 1:
                    s = str()
                    for k in range(n):
                        s += data[i][j+k]

                    if dtype == 'unsigned int':
                        data[i][j] = int(s, 16)
                    elif dtype == 'signed int':
                        s = int(s, 16)
                        b = s.to_bytes(n, 'big', signed=False)
                        s = int.from_bytes(b, 'big', signed=True)
                        data[i][j] = s
                    elif dtype in ['hex', 'bcd', 'bool']:
                        data[i][j] = s
                elif n == 1:
                    pass
                else:
                    raise ValueError

        self.memomaptable.set_data(data)
        # self.memomaptable.update()

    def write(self):
        """"""
        # self.memomaptable.tablewidget.

    def save(self):
        for i in range(self.memomaptable.max_row):
            text = f'{i:02X} :'
            for j in range(self.memomaptable.max_column):
                text += f', {int(self.memomaptable.tablewidget.item(i, j).text(), 16):02X}'
            print(text)

    def clear(self):
        pass


def main():

    app = QApplication(sys.argv)
    widget = MemoMapWindow()
    # widget.memomaptable.set_data(data)
    widget.show()
    widget.raise_()
    sys.exit(app.exec_())


if __name__ == "__main__":
    main()

```