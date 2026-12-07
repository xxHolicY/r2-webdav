# r2-webdav

为同一个 webdav R2 桶提供 WebDAV 接口的 Cloudflare Worker，fork 自 abersheeran/r2-webdav。上传、下载、删除经由标准 WebDAV 方法到达这里。

## Language

**访问日志**:
记录每一次上传、下载、删除的条目集合，写在桶内 `logs/` 目录下，由 r2-webdav 和 r2-explorer 两侧共同写入，由 r2-explorer 提供按日期查看页。
_Avoid_: audit log、操作记录

**动作**:
一条访问日志描述的操作，只可能是 上传（upload）、下载（download）、删除（delete）三种之一。WebDAV 方法映射：PUT＝上传，GET/HEAD＝下载，DELETE＝删除。

**来源**:
一条访问日志的产生入口，webdav（WebDAV 接口）或 web（文件管理网页）。
