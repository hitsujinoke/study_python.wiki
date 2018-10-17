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

```
[TABLE]
max_column = 16
max_row = 256

[DATA TYPE]
0000 = 4, bcd, f1
0001 = *, *, *
0002 = *, *, *
0003 = *, *, *
0004 = 4, bcd, f2
0005 = *, *, *
0006 = *, *, *
0007 = *, *, *
0008 = 4, bcd, f3
0009 = *, *, *
000A = *, *, *
000B = *, *, *
000C = 4, bcd, f4
000D = *, *, *
000E = *, *, *
000F = *, *, *
0010 = 1, hex, h1
0011 = 1, hex, h2
0012 = 1, hex, h3
0013 = 1, hex, h4
0014 = 1, hex, h5
0015 = 1, hex, h6
0016 = 1, hex, h7
0017 = 1, hex, h8
0018 = 1, hex, h9
0019 = 1, hex, h10
001A = 1, hex, h11
001B = 1, hex, h12
001C = 1, hex, h13
001D = 1, hex, h14
001E = 1, hex, h15
001F = 1, hex, h16
0020 = 1, bool, b1
0021 = 1, bool, b2
0022 = 1, bool, b3
0023 = 1, bool, b4
0024 = 1, bool, b5
0025 = 1, bool, b6
0026 = 1, bool, b7
0027 = 1, bool, b8
0028 = 1, bool, b9
0029 = 1, bool, b10
002A = 1, bool, b11
002B = 1, bool, b12
002C = 1, bool, b13
002D = 1, bool, b14
002E = 1, bool, b15
002F = 1, bool, b16
0030 = 1, bcd, n1
0031 = 1, bcd, n2
0032 = 1, bcd, n3
0033 = 1, bcd, n4
0034 = 1, bcd, n5
0035 = 1, bcd, n6
0036 = 1, bcd, n7
0037 = 1, bcd, n8
0038 = 1, bcd, n9
0039 = 1, bcd, n10
003A = 1, bcd, n11
003B = 1, bcd, n12
003C = 1, bcd, n13
003D = 1, bcd, n14
003E = 1, bcd, n15
003F = 1, bcd, n16
0040 = 2, signed int, i1
0041 = *, *, *
0042 = 2, signed int, i2
0043 = *, *, *
0044 = 2, signed int, i3
0045 = *, *, *
0046 = 2, signed int, i4
0047 = *, *, *
0048 = 2, unsigned int, i5
0049 = *, *, *
004A = 2, unsigned int, i6
004B = *, *, *
004C = 2, unsigned int, i7
004D = *, *, *
004E = 2, unsigned int, i8
004F = *, *, *
0050 = 1, signed int, i9
0051 = 1, signed int, i10
0052 = 1, signed int, i11
0053 = 1, signed int, i12
0054 = 1, signed int, i13
0055 = 1, signed int, i14
0056 = 1, signed int, i15
0057 = 1, signed int, i16
0058 = 1, signed int, i17
0059 = 1, unsigned int, i18
005A =1, unsigned int, i19
005B =1, unsigned int, i20
005C =1, unsigned int, i21
005D =1, unsigned int, i22
005E =1, unsigned int, i23
005F =1, unsigned int, i24
```