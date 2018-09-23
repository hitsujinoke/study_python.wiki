```Python
import matplotlib.pyplot as plt
import numpy as np
import pandas as pd
import scipy.stats as stats
from pandas.core.dtypes.common import (is_dict_like, is_list_like,
                                       is_nested_list_like)

import universalcolor as uc


class ProbData(pd.Series):
    def __init__(self, data=None, name=None, dtype='float64'):
        s = pd.Series(data, dtype=dtype)
        s = s.sort_values()
        _mean, _std = s.mean(), s.std()
        n = len(s)
        ppf = stats.norm.ppf([(i+0.5)/n for i in range(n)])
        super().__init__(ppf, s.values, dtype=dtype, name=name)
        self._mean = _mean
        self._std = _std


class ProbPlotData():
    def __init__(self, data=None, names=None, dtype='float64', sigma_level=6):

        if is_dict_like(data):
            # data is dict like
            self.data = [ProbData(item, dtype=dtype, name=name) for name, item in data.items()]
        elif names and is_nested_list_like(data):
            # data is nested list like and has names
            assert len(names) == len(data)
            self.data = [ProbData(item, dtype=dtype, name=name) for name, item in zip(names, data)]
        elif is_nested_list_like(data):
            # data is nested list like and not has names
            self.data = [ProbData(item, dtype=dtype) for item in data]
        else:
            # data is not nested list like
            self.data = [ProbData(data, dtype=dtype, name=names)]

        self.sigma_level = sigma_level
        self.set_control_limit(np.nan, np.nan)

    @property
    def sigma_level(self):
        return self._sigma_level

    @sigma_level.setter
    def sigma_level(self, n):
        self._sigma_level = n

    def set_control_limit(self, a, b, color=uc.red, linewidth=None):
        ucl = lcl = np.nan
        self.control_limit_line_color = color
        self.control_limit_line_width = linewidth

        if isinstance(b, str):
            return
        elif isinstance(a, str):
            if a in '≦<＜':
                ucl = b
            elif a in '≧>＞':
                lcl = b
            elif a in '＝=':
                lcl = b
                ucl = b
        else:
            lcl = a
            ucl = b

        self.lcl = pd.Series(
            [-self.sigma_level, self.sigma_level],
            [lcl, lcl])

        self.ucl = pd.Series(
            [-self.sigma_level, self.sigma_level],
            [ucl, ucl])

    def plot_sub_control_limit(self, a=np.nan, b=np.nan, *, ax):
        for k, v in self.lcl.items():
            pd.Series([v, v], [a, k]).plot(
                color=self.control_limit_line_color,
                linewidth=self.control_limit_line_width,
                ax=ax)
        for k, v in self.ucl.items():
            pd.Series([v, v], [b, k]).plot(
                color=self.control_limit_line_color,
                linewidth=self.control_limit_line_width,
                ax=ax)

    def probplot(self, style='D', color=uc.blue,  # linewidth=0.5,
                 fontsize=14, *args, ax, **kwargs):

        self.lcl.plot(color=self.control_limit_line_color,
                      linewidth=self.control_limit_line_width, ax=ax)
        self.ucl.plot(color=self.control_limit_line_color,
                      linewidth=self.control_limit_line_width, ax=ax)

        if is_list_like(color):
            assert len(color) == len(self.data)
        else:
            color = [color] * len(self.data)

        handles, names = list(), list()
        for s, c in zip(self.data, color):
            x = s.plot(style=style, color=c, ax=ax, legend=True, *args, **kwargs)
            handles.append(x.lines[-1])
            names.append(s.name)

        ymin, ymax = ax.get_ylim()
        _ymin, _ymax = int(ymin), int(ymax)
        yrange = np.array(ax.get_ylim())

        for s, c in zip(self.data, color):
            xrange = s._mean + s._std * yrange
            fittedLine = pd.Series(yrange, xrange)
            fittedLine.plot(color=c, ax=ax)  # , linewidth=0.5)

        xmin, xmax = ax.get_xlim()

        self.plot_sub_control_limit(a=xmin, b=xmax, ax=ax)

        ax.legend(handles=handles, labels=names, loc='upper left')

        ax.tick_params(labelbottom=False)
        ax.tick_params(labelleft=False)
        ax.tick_params(which='both', width=0)

        _dy = stats.norm.cdf(range(_ymin, _ymax+1))
        dy = stats.norm.ppf(_dy, loc=0, scale=1)

        ax.hlines(dy, xmin, xmax, color=uc.grey, linestyles='dashed', linewidth=0.5)
        ax.vlines(ax.get_xticks(), ymin, ymax, color=uc.grey, linestyles='dashed', linewidth=0.5)

        ax.set_xlim([xmin, xmax])
        ax.set_ylim([ymin, ymax])

        for i in ax.get_xticks()[1:-1]:
            plt.text(float(i), ymin-0.1, f'{round(i, 10)}',
                     ha='center', va='top', fontsize=fontsize)

        for i, v in enumerate(dy):
            plt.text(xmin-0.01, v, f'{round(v, 10):.0f}σ = {_dy[i]:.6%}',
                     ha='right', va='center', fontsize=fontsize)


def probplot(fname, data, names=None, colors=None, control_limit=(np.nan, np.nan),
             sigma_level=4,
             figsize=(12, 9), bbox_inches='tight', pad_inches=0.3,
             *args, **kwargs):
    prob_plot_data = ProbPlotData(data, names)
    fig = plt.figure(figsize=figsize, dpi=200)
    ax = fig.add_subplot(111)
    prob_plot_data.sigma_level = sigma_level
    prob_plot_data.set_control_limit(*control_limit)
    prob_plot_data.probplot(color=colors, ax=ax, *args, **kwargs)
    fig.savefig(fname, bbox_inches=bbox_inches, pad_inches=pad_inches, *args, **kwargs)


def main():
    raw_datas = ([np.random.normal(40, 0.1) for i in range(100)],
                 [np.random.normal(40.01, 0.11) for i in range(100)],
                 [np.random.normal(40.02, 0.12) for i in range(100)])
    names = 'AA', 'BB', 'CC'
    # colors = uc.pink, uc.skyblue, uc.purple
    # colors = uc.red, uc.green, uc.blue
    colors = uc.orange, uc.green, uc.skyblue
    limit = '>', 39.5

    probplot('test.png', raw_datas, names, colors, limit,
             marker='D', markerfacecolor='none', title='TEST')


if __name__ == '__main__':
    main()

```