# Software Installation on cnode

## 1\) Setup and Use Software -- for users


> You need to do almost nothing because our admins have done a lot for you \(see sections 2\) and 3\) in detail\).

**Here is an example of my .bashrc: /home/john/.bashrc \(see also /home/john/shortcuts\)**

## 2\) Installation of Bioinformatics Software -- for admins

**Tools**

| Software | Version | Installation Method | Person | Installation Date |
| :--- | :--- | :--- | :--- | :--- |
| bowtie | 1.2.0 | bioconda | Yang Li | 2018.4.9 17:00 |
| bowtie2 | 2.3.0 | bioconda | Yang Li | 2018.4.9 17:00 |
| bwa | 0.7.15 | bioconda | Yang Li | 2018.4.9 17:00 |
| star | 2.5.4a | bioconda | Yang Li | 2018.4.9 17:00 |
| samtools | 1.7 | bioconda | Yang Li | 2018.4.9 17:00 |
| bedtools | 2.27.1 | bioconda | Yang Li | 2018.4.9 17:00 |
| FASTX-Toolkit | 0.0.14 | bioconda | Yang Li | 2018.4.9 17:00 |
| fastqc | 0.11.5 | bioconda | Yang Li | 2018.4.9 17:00 |
| cutadapt | 1.16 | bioconda | Yang Li | 2018.4.9 17:00 |
| Trimmomatic | 0.36 | bioconda | Yang Li | 2018.4.9 17:00 |
| HTSeq | 0.9.1 | bioconda | Yang Li | 2018.4.9 17:00 |
| Homer | v4.9 | perl | Yang Li | 2018.4.18 16:00 |
| sra toolkit | 2.9.0 | compiled binaries | Yang Li | 2018.4.18 16:00 |
| ucsc Kent Utilities | lastest | compiled binaries | Yang Li | 2018.4.18 16:00 |

**Packages**

| Software | Type | Person | Installation Date |
| :--- | :--- | :--- | :--- |
| bioconductor | R | Yang Li | 2018.4.10 10:00 |
| edgeR | R | Yang Li | 2018.4.10 10:00 |
| DESeq2 | R | Yang Li | 2018.4.10 10:00 |





## 3\) Installation of System Software -- for admins


| Software | Installation Method and Path | Person | Installation Date |
| :--- | :--- | :--- | :--- |
| R | \(sudo\) yum install | John | 2018.4.4. 8:30pm |
| tmux | \(sudo\) yum install | John | 2018.4.8. 3:30pm |
| anaconda/python 2 and 3 | /apps/anaconda2 and 3 | Binbin | 2018.4. |

* **setup locale ** -- John 2018.4.5. 09:20am

```bash
sudo vim /etc/environment
LANG=en_US.utf-8
LC_ALL=en_US.utf-8
```

* **设置系统时间为中国时区并启用NTP同步 **-- John 2018.4.5. 09:20am

```bash
yum install ntp #安装ntp服务
systemctl enable ntpd #开机启动服务
systemctl start ntpd #启动服务
timedatectl set-timezone Asia/Shanghai #更改时区
timedatectl set-ntp yes #启用ntp同步
ntpq -p #同步时间
```

* **设置yum镜像服务器** \(CentOS\) -- Binbin

添加清华的镜像服务器可提高下载速度，具体设置方法见：
\([https://mirrors.tuna.tsinghua.edu.cn/help/centos/](https://mirrors.tuna.tsinghua.edu.cn/help/centos/)\).

* **设置R/Bioconductor镜像服务器** -- Binbin

在`/usr/lib64/R/etc/Rprofile.site`（系统）或`~/.Rprofile`（用户）文件中加入：

```R
options("repos" = c(CRAN="https://mirrors.tuna.tsinghua.edu.cn/CRAN/"))
options(BioC_mirror="https://mirrors.tuna.tsinghua.edu.cn/bioconductor")
```

* **设置pip \(Python\)镜像服务器** -- Binbin

**临时使用**

```
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple some-package
```

注意，`simple` 不能少, 是 `https` 而不是 `http`

**设为系统默认**

修改 `/etc/pip.conf`

```
[global]
index-url = https://pypi.tuna.tsinghua.edu.cn/simple
```

* **修改ssh端口号**
编辑`/etc/ssh/sshd_config`，加入：
```
ListenAddress <host>:<ssh_port>
```

禁用SELinux：

```bash
setenforce permissive
```

编辑`/etc/sysconfig/selinux`，修改`SELINUX`为`permissive`，开机默认禁用SELinux:

```
SELINUX=permissive
```

之后运行以下命令重启sshd：

```bash
systemctl restart sshd
```

之后开启防火墙，允许ssh端口：

```bash
firewall-cmd --add-port=<ssh_port>/tcp --permanent --zone=public
firewall-cmd --reload
```

* **限制用户进程内存**

编辑`/etc/security/limits.conf`，加入：

```
* hard rss 32768000
* hard as 32768000
```

可设置最大内存为32GB，超出将会被系统kill掉。

* **安装Anaconda和设置镜像服务器 **-- Binbin

/apps/anaconda2 /apps/anaconda3，分别对应Python 2和Python 3版本。

可以在 ~/.bashrc 里加入：

`export PATH="/apps/anaconda2/bin:$PATH"`

**设置镜像服务器**

```bash
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/bioconda/
conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/pro/
conda config --add default_channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/pro/
conda config --add default_channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
conda config --add default_channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/main/
conda config --add default_channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/conda-forge/
conda config --add default_channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/cloud/bioconda/
conda config --set show_channel_urls yes
```



