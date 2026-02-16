<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>图片批量重命名工具</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: Arial, sans-serif;
            max-width: 800px;
            margin: 2rem auto;
            padding: 0 1rem;
            line-height: 1.6;
        }
        .container {
            background: #f5f5f5;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        h1 {
            text-align: center;
            margin-bottom: 2rem;
            color: #333;
        }
        .upload-area {
            border: 2px dashed #ccc;
            padding: 3rem;
            text-align: center;
            margin-bottom: 2rem;
            border-radius: 4px;
            cursor: pointer;
            transition: all 0.3s;
            background-color: #fff;
        }
        .upload-area:hover {
            border-color: #666;
        }
        .upload-area.active {
            border-color: #4CAF50;
            background-color: #f9fff9;
        }
        #file-input {
            display: none;
        }
        .progress {
            height: 20px;
            background: #eee;
            border-radius: 10px;
            margin: 1rem 0;
            overflow: hidden;
        }
        .progress-bar {
            height: 100%;
            background: #4CAF50;
            width: 0%;
            transition: width 0.3s;
        }
        #status {
            margin: 1rem 0;
            color: #666;
            min-height: 1.6em;
        }
        #status.loading {
            color: #4CAF50;
        }
        #status.error {
            color: #f44336;
        }
        #result-list {
            margin: 1rem 0;
            max-height: 300px;
            overflow-y: auto;
            border: 1px solid #ddd;
            padding: 1rem;
            border-radius: 4px;
            background-color: #fff;
        }
        button {
            background: #4CAF50;
            color: white;
            border: none;
            padding: 0.8rem 2rem;
            border-radius: 4px;
            cursor: pointer;
            font-size: 1rem;
            margin-top: 1rem;
        }
        button:disabled {
            background: #ccc;
            cursor: not-allowed;
        }
        .file-item {
            padding: 0.5rem;
            border-bottom: 1px solid #eee;
        }
        .upload-tips {
            font-size: 0.9rem;
            color: #888;
            margin-top: 0.5rem;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>图片批量重命名工具</h1>
        
        <div class="upload-area" id="upload-area">
            <p>点击上传图片/文件夹</p>
            <p class="upload-tips">支持单张/多张图片，或整个文件夹上传</p>
            <input type="file" id="file-input" webkitdirectory directory multiple accept="image/jpeg,image/png,image/gif,image/bmp">
        </div>
        
        <div class="progress">
            <div class="progress-bar" id="progress-bar"></div>
        </div>
        
        <div id="status">准备就绪，点击上传区域选择图片/文件夹</div>
        
        <div id="result-list"></div>
        
        <button id="download-btn" disabled>下载重命名后的图片</button>
    </div>

    <!-- 引入Tesseract OCR库 -->
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5.0.5/dist/tesseract.min.js"></script>
    <script>
        // 全局变量
        let imageFiles = [];
        let renamedFiles = [];
        let isProcessing = false;
        let nameCounter = {}; // 记录每个姓名的出现次数

        // 初始化
        document.addEventListener('DOMContentLoaded', () => {
            updateStatus('准备就绪，点击上传区域选择图片/文件夹');
            initEventListeners();
        });

        // 更新状态提示
        function updateStatus(text, type = '') {
            const statusEl = document.getElementById('status');
            statusEl.textContent = text;
            statusEl.className = type;
        }

        // 初始化事件监听
        function initEventListeners() {
            const uploadArea = document.getElementById('upload-area');
            const fileInput = document.getElementById('file-input');

            // 上传区域点击事件
            uploadArea.addEventListener('click', () => {
                if (isProcessing) return;
                fileInput.click();
            });

            // 文件选择事件
            fileInput.addEventListener('change', handleFileSelect);

            // 拖拽事件优化
            uploadArea.addEventListener('dragover', (e) => {
                e.preventDefault();
                e.stopPropagation();
                uploadArea.classList.add('active');
            });

            uploadArea.addEventListener('dragleave', (e) => {
                e.preventDefault();
                e.stopPropagation();
                uploadArea.classList.remove('active');
            });

            uploadArea.addEventListener('drop', (e) => {
                e.preventDefault();
                e.stopPropagation();
                uploadArea.classList.remove('active');
                
                if (isProcessing) {
                    updateStatus('正在处理文件，请等待...', 'error');
                    return;
                }
                
                if (e.dataTransfer.files && e.dataTransfer.files.length > 0) {
                    handleFiles(e.dataTransfer.files);
                } else {
                    updateStatus('未检测到有效文件', 'error');
                }
            });

            // 下载按钮点击事件
            document.getElementById('download-btn').addEventListener('click', downloadAllFiles);
        }

        // 处理文件选择
        function handleFileSelect(e) {
            if (isProcessing) {
                updateStatus('正在处理文件，请等待...', 'error');
                return;
            }
            handleFiles(e.target.files);
        }

        // 处理上传的文件
        async function handleFiles(files) {
            if (!files || files.length === 0) {
                updateStatus('未选择任何文件', 'error');
                return;
            }

            // 过滤出图片文件
            imageFiles = Array.from(files).filter(file => {
                return file.type.startsWith('image/');
            });

            if (imageFiles.length === 0) {
                updateStatus('未选择图片文件，请选择图片格式的文件（JPG/PNG等）', 'error');
                return;
            }

            // 重置计数器
            nameCounter = {};
            
            // 标记为处理中
            isProcessing = true;
            updateStatus(`已选择 ${imageFiles.length} 张图片，开始识别文字...`, 'loading');
            document.getElementById('progress-bar').style.width = '0%';
            document.getElementById('download-btn').disabled = true;
            
            // 清空结果列表
            document.getElementById('result-list').innerHTML = '';
            
            // 重置重命名文件列表
            renamedFiles = [];

            try {
                // 逐个处理图片
                for (let i = 0; i < imageFiles.length; i++) {
                    const file = imageFiles[i];
                    await processImage(file, i + 1);
                    // 更新整体进度
                    const overallProgress = Math.round(((i + 1) / imageFiles.length) * 100);
                    document.getElementById('progress-bar').style.width = `${overallProgress}%`;
                }

                updateStatus(`处理完成！共识别 ${renamedFiles.length} 张图片`);
                document.getElementById('download-btn').disabled = false;
            } catch (error) {
                console.error('文件处理失败:', error);
                updateStatus(`处理失败: ${error.message}`, 'error');
            } finally {
                // 取消处理中标记
                isProcessing = false;
            }
        }

        // 处理单张图片
        async function processImage(file, index) {
            try {
                updateStatus(`正在处理第 ${index}/${imageFiles.length} 张图片: ${file.name}`, 'loading');
                
                // 直接使用Tesseract.recognize（v5推荐用法）
                const result = await Tesseract.recognize(
                    file,          // 图片文件
                    'chi_sim',     // 简体中文
                    {
                        logger: m => {
                            // 显示识别进度
                            if (m.status === 'recognizing text') {
                                const progress = Math.round(m.progress * 100);
                                console.log(`识别进度: ${progress}%`);
                            }
                        }
                    }
                );
                
                const text = result.data.text || '';
                
                // 提取姓名（升级后的精准规则）
                const baseName = extractName(text);
                let finalName = baseName || `未知姓名_${index}`;
                
                // 增加计数器
                if (!nameCounter[finalName]) {
                    nameCounter[finalName] = 1;
                } else {
                    nameCounter[finalName]++;
                }
                
                // 添加序号
                const nameWithNumber = `${finalName}${String(nameCounter[finalName]).padStart(2, '0')}`;
                
                // 生成新文件名
                const ext = file.name.split('.').pop();
                const newFileName = `${nameWithNumber}.${ext}`;
                
                // 创建重命名后的文件
                const renamedFile = new File([file], newFileName, { type: file.type });
                renamedFiles.push(renamedFile);
                
                // 更新结果列表
                const resultList = document.getElementById('result-list');
                const item = document.createElement('div');
                item.className = 'file-item';
                item.innerHTML = `
                    <strong>原文件名：</strong>${file.name}<br>
                    <strong>识别原文：</strong>${text.substring(0, 200)}${text.length > 200 ? '...' : ''}<br>
                    <strong>提取姓名：</strong>${finalName}<br>
                    <strong>最终文件名：</strong>${newFileName}
                `;
                resultList.appendChild(item);

                return renamedFile;
            } catch (error) {
                console.error(`处理图片 ${file.name} 失败:`, error);
                updateStatus(`处理第 ${index} 张图片 "${file.name}" 时出错`, 'error');
                return null;
            }
        }

        // 验证是否符合中国人姓名习惯
        function isValidChineseName(name) {
            if (!name || typeof name !== 'string') return false;
            
            // 检查长度
            if (name.length < 2 || name.length > 4) return false;
            
            // 检查是否全部为中文字符
            if (!/^[\u4e00-\u9fa5]+$/.test(name)) return false;
            
            // 常见的中国姓氏（前缀）
            const commonSurnames = [
                '赵', '钱', '孙', '李', '周', '吴', '郑', '王', '冯', '陈', '褚', '卫', '蒋', '沈', '韩', '杨',
                '朱', '秦', '尤', '许', '何', '吕', '施', '张', '孔', '曹', '严', '华', '金', '魏', '陶', '姜',
                '戚', '谢', '邹', '喻', '柏', '水', '窦', '章', '云', '苏', '潘', '葛', '奚', '范', '彭', '郎',
                '鲁', '韦', '昌', '马', '苗', '凤', '花', '方', '俞', '任', '袁', '柳', '酆', '鲍', '史', '唐',
                '费', '廉', '岑', '薛', '雷', '贺', '倪', '汤', '滕', '殷', '罗', '毕', '郝', '邬', '安', '常',
                '乐', '于', '时', '傅', '皮', '卞', '齐', '康', '伍', '余', '元', '卜', '顾', '孟', '平', '黄',
                '和', '穆', '萧', '尹', '姚', '邵', '湛', '汪', '祁', '毛', '禹', '狄', '米', '贝', '明', '臧',
                '计', '伏', '成', '戴', '谈', '宋', '茅', '庞', '熊', '纪', '舒', '屈', '项', '祝', '董', '梁',
                '杜', '阮', '蓝', '闵', '席', '季', '麻', '强', '贾', '路', '娄', '危', '江', '童', '颜', '郭',
                '梅', '盛', '林', '刁', '钟', '徐', '邱', '骆', '高', '夏', '蔡', '田', '樊', '胡', '凌', '霍',
                '虞', '万', '支', '柯', '昝', '管', '卢', '莫', '经', '房', '裘', '缪', '干', '解', '应', '宗',
                '丁', '宣', '贲', '邓', '郁', '单', '杭', '洪', '包', '诸', '左', '石', '崔', '吉', '钮', '龚',
                '程', '嵇', '邢', '滑', '裴', '陆', '荣', '翁', '荀', '羊', '於', '惠', '甄', '曲', '家', '封',
                '芮', '羿', '储', '靳', '汲', '邴', '糜', '松', '井', '段', '富', '巫', '乌', '焦', '巴', '弓',
                '牧', '隗', '山', '谷', '车', '侯', '宓', '蓬', '全', '郗', '班', '仰', '秋', '仲', '伊', '宫',
                '宁', '仇', '栾', '暴', '甘', '钭', '厉', '戎', '祖', '武', '符', '刘', '景', '詹', '束', '龙',
                '叶', '幸', '司', '韶', '郜', '黎', '蓟', '薄', '印', '宿', '白', '怀', '蒲', '邰', '从', '鄂',
                '索', '咸', '籍', '赖', '卓', '蔺', '屠', '蒙', '池', '乔', '阴', '郁', '胥', '能', '苍', '双',
                '闻', '莘', '党', '翟', '谭', '贡', '劳', '逄', '姬', '申', '扶', '堵', '冉', '宰', '郦', '雍',
                '舄', '璩', '桑', '桂', '濮', '牛', '寿', '通', '边', '扈', '燕', '冀', '郏', '浦', '尚', '农',
                '温', '别', '庄', '晏', '柴', '瞿', '阎', '充', '慕', '连', '茹', '习', '宦', '艾', '鱼', '容',
                '向', '古', '易', '慎', '戈', '廖', '庾', '终', '暨', '居', '衡', '步', '都', '耿', '满', '弘',
                '匡', '国', '文', '寇', '广', '禄', '阙', '东', '欧', '殳', '沃', '利', '蔚', '越', '夔', '隆',
                '师', '巩', '厍', '聂', '晁', '勾', '敖', '融', '冷', '訾', '辛', '阚', '那', '简', '饶', '空',
                '曾', '毋', '沙', '乜', '养', '鞠', '须', '丰', '巢', '关', '蒯', '相', '查', '后', '荆', '红',
                '游', '竺', '权', '逯', '盖', '益', '桓', '公', '万俟', '司马', '上官', '欧阳', '夏侯', '诸葛',
                '闻人', '东方', '赫连', '皇甫', '尉迟', '公羊', '澹台', '公冶', '宗政', '濮阳', '淳于', '单于',
                '太叔', '申屠', '公孙', '仲孙', '轩辕', '令狐', '钟离', '宇文', '长孙', '慕容', '鲜于', '闾丘',
                '司徒', '司空', '亓官', '司寇', '仉', '督', '子车', '颛孙', '端木', '巫马', '公西', '漆雕', '乐正',
                '壤驷', '公良', '拓跋', '夹谷', '宰父', '榖梁', '晋', '楚', '闫', '法', '汝', '鄢', '涂', '钦',
                '段干', '百里', '东郭', '南门', '呼延', '归', '海', '羊舌', '微生', '岳', '帅', '缑', '亢', '况',
                '后', '有', '琴', '梁丘', '左丘', '东门', '西门', '商', '牟', '佘', '佴', '伯', '赏', '南宫', '墨',
                '哈', '谯', '笪', '年', '爱', '阳', '佟', '第五', '言', '福', '百', '家', '姓'
            ];
            
            // 检查是否以常见姓氏开头
            let hasValidSurname = false;
            for (const surname of commonSurnames) {
                if (name.startsWith(surname)) {
                    hasValidSurname = true;
                    break;
                }
            }
            
            // 如果不是常见姓氏开头，至少要有两个字符（因为中文姓名最少两字）
            if (!hasValidSurname && name.length < 2) return false;
            
            // 一些特殊字符在姓名中通常不会出现
            const invalidChars = /[0-9a-zA-Z]/; // 不应包含数字和字母
            if (invalidChars.test(name)) return false;
            
            return true;
        }

        // 提取姓名（核心升级函数 - 按照您指定的5条规则）
        function extractName(text) {
            if (!text) return null;
            
            // 规则1：先处理文本，去除所有空格和标点符号
            let processedText = text.replace(/[\s\n\r\t\(\)\[\]\{\}\<\>\,\.\!\@\#\$\%\^\&\*\+\=\|\`\'\"\;\:\-\—\——]/g, '');
            
            // 规则2：提取"老年人身份证："前面的2-3个字
            let match = processedText.match(/(.{2,3})老年人身份证/);
            if (match && match[1]) {
                const extractedName = match[1];
                if (isValidChineseName(extractedName)) {
                    return extractedName.substring(0, 3);
                }
            }
            
            // 规则3：提取"老年人姓名"后面的2-3个字
            match = processedText.match(/老年人姓名(.{2,3})/);
            if (match && match[1]) {
                const extractedName = match[1];
                if (isValidChineseName(extractedName)) {
                    return extractedName.substring(0, 3);
                }
            }
            
            // 规则3续：如果没有"老年人姓名"，则提取"名"或"姓名"后面的2-3个字
            match = processedText.match(/姓名(.{2,3})/);
            if (match && match[1]) {
                const extractedName = match[1];
                if (isValidChineseName(extractedName)) {
                    return extractedName.substring(0, 3);
                }
            }
            
            match = processedText.match(/名(.{2,3})/);
            if (match && match[1]) {
                const extractedName = match[1];
                if (isValidChineseName(extractedName)) {
                    return extractedName.substring(0, 3);
                }
            }
            
            // 规则4：如果没有"老年人身份证："，则提取"身份证"前面的2-3个字
            match = processedText.match(/(.{2,3})身份证/);
            if (match && match[1]) {
                const extractedName = match[1];
                if (isValidChineseName(extractedName)) {
                    return extractedName.substring(0, 3);
                }
            }
            
            // 规则5：根据中国人名字的命名习惯做反复验证
            // 如果上述规则都没有找到合适的姓名，则在原始文本中查找可能的姓名模式
            
            // 在原始文本中查找可能的姓名
            const originalText = text;
            
            // 查找"姓名"或"名字"后的中文字符（考虑可能有空格或标点）
            const patterns = [
                /(?:姓名|名字)[:：:\s]*([^\s\n\r\t\(\)\[\]\{\}\<\>\,\.\!\@\#\$\%\^\&\*\+\=\|\`\'\"]{2,4})[身\s\n\r\t]/i,
                /(?:姓名|名字)[\s\n\r\t]*[:：:\s]*([^\s\n\r\t\(\)\[\]\{\}\<\>\,\.\!\@\#\$\%\^\&\*\+\=\|\`\'\"]{2,4})/i,
                /(?:姓名|名字)[\s\n\r\t]*([^\s\n\r\t\(\)\[\]\{\}\<\>\,\.\!\@\#\$\%\^\&\*\+\=\|\`\'\"]{2,4})[身\s\n\r\t]/i
            ];
            
            for (const pattern of patterns) {
                const match = originalText.match(pattern);
                if (match && match[1]) {
                    const cleanName = match[1].replace(/[^\u4e00-\u9fa5]/g, '');
                    if (cleanName && isValidChineseName(cleanName)) {
                        return cleanName.substring(0, 3);
                    }
                }
            }
            
            // 从原始文本中寻找2-3个连续的中文字符
            const chineseChars = originalText.match(/[\u4e00-\u9fa5]{2,4}/g) || [];
            
            // 定义停用词，排除明显不是姓名的词
            const stopWords = ['中华人民共和国', '中华人民共和', '人民共和国', '中华人', '身份证', '身份证号', '姓名', '名字', 
                              '民族', '性别', '出生', '地址', '有效期', '老人', '老人身', '人身', '身份', '证号', '机构', '服务', 
                              '结算', '清音', '本次', '计算', '疆天', '年月', '机构服务', '退费', '单老', '年人', '人姓', '名', 
                              '中华人民共和国居民身份证', '居民身份证', '居民身', '民身份', '身份證', '證件', '证件', '个人', '个人信息',
                              '信息', '数据', '号码', '号', '省', '市', '县', '区', '镇', '乡', '村', '街道', '路', '号', '楼', '栋', '单元', 
                              '室', '电话', '手机', '联系方式', '联系', '方式', '邮编', '邮政', '编码', '日期', '时间', '年', '月', '日', 
                              '时', '分', '秒', '金额', '费用', '账单', '收据', '凭证', '证明', '申请', '审批', '审核', '办理', '业务', 
                              '管理', '系统', '平台', '网站', '网址', '链接', '邮箱', '邮件', '电子', '邮件地址', '账户', '账号', '密码',
                              '登录', '注册', '认证', '授权', '许可', '协议', '合同', '条款', '规定', '标准', '规范', '要求', '条件', 
                              '资格', '能力', '技能', '经验', '学历', '学位', '专业', '学科', '领域', '行业', '职业', '职位', '职务', 
                              '职称', '级别', '等级', '分类', '种类', '类型', '样式', '规格', '尺寸', '重量', '体积', '数量', '质量',
                              '品质', '性能', '功能', '作用', '效果', '结果', '成果', '成就', '成绩', '分数', '评价', '评分', '打分', 
                              '排名', '顺序', '先后', '时间', '周期', '阶段', '步骤', '程序', '流程', '操作', '执行', '实施', '落实', 
                              '完成', '结束', '终止', '停止', '暂停', '继续', '开始', '启动', '激活', '运行', '工作', '劳动', '生产', 
                              '制造', '加工', '组装', '拆卸', '维修', '保养', '检查', '检验', '测试', '试验', '实验', '研究', '探索', 
                              '发现', '发明', '创新', '创造', '改革', '变革', '变化', '变动', '调整', '改善', '改进', '优化', '提升',
                              '提高', '增强', '加强', '深化', '推进', '促进', '推动', '带动', '引导', '指导', '辅导', '培训', '教育', 
                              '学习', '掌握', '理解', '认识', '了解', '熟悉', '精通', '熟练', '擅长', '专长', '特长', '优势', '优点', 
                              '好处', '利益', '收益', '收入', '利润', '盈利', '成本', '支出', '费用', '开支', '消费', '花费', '投资', 
                              '理财', '金融', '银行', '贷款', '借款', '还款', '还贷', '利息', '利率', '汇率', '价格', '价值', '价格', 
                              '价值', '资产', '财产', '财富', '资金', '现金', '货币', '币种', '汇率', '兑换', '交易', '买卖', '购买', 
                              '销售', '出售', '租赁', '租用', '借用', '归还', '返还', '退还', '退款', '退货', '取消', '撤销', '撤回', 
                              '撤消', '废除', '废弃', '丢弃', '抛弃', '放弃', '舍弃', '牺牲', '奉献', '贡献', '付出', '投入', '奉献', 
                              '忠诚', '诚实', '诚信', '信任', '信赖', '可靠', '可信', '真实', '确实', '确切', '准确', '精确', '精密', 
                              '细致', '周密', '严密', '严格', '严谨', '严肃', '认真', '负责', '敬业', '专业', '专心', '专注', '集中', 
                              '注意', '留意', '关心', '关注', '重视', '珍惜', '宝贵', '珍贵', '重要', '关键', '核心', '中心', '重点', 
                              '要点', '难点', '热点', '焦点', '亮点', '特色', '特点', '特征', '属性', '性质', '本质', '根本', '基础', 
                              '基本', '根本', '原则', '准则', '规则', '规律', '法则', '定理', '公式', '方程', '算式', '计算', '运算', 
                              '数学', '几何', '代数', '物理', '化学', '生物', '地理', '历史', '文学', '艺术', '音乐', '舞蹈', '绘画', 
                              '书法', '摄影', '电影', '电视', '广播', '媒体', '新闻', '报纸', '杂志', '书籍', '阅读', '写作', '创作', 
                              '编辑', '出版', '发行', '销售', '营销', '推广', '宣传', '广告', '品牌', '商标', '专利', '版权', '知识产权'];
            
            for (const candidate of chineseChars) {
                // 排除停用词和不符合姓名习惯的词
                if (candidate.length >= 2 && candidate.length <= 3 && 
                    !stopWords.includes(candidate) && isValidChineseName(candidate)) {
                    return candidate;
                }
            }
            
            return null;
        }

        // 下载所有重命名后的文件
        function downloadAllFiles() {
            if (renamedFiles.length === 0) {
                alert('没有可下载的文件');
                return;
            }

            // 逐个下载文件（延迟避免浏览器拦截）
            renamedFiles.forEach((file, index) => {
                setTimeout(() => {
                    const a = document.createElement('a');
                    const url = URL.createObjectURL(file);
                    a.href = url;
                    a.download = file.name;
                    document.body.appendChild(a);
                    a.click();
                    document.body.removeChild(a);
                    // 释放URL对象
                    setTimeout(() => URL.revokeObjectURL(url), 1000);
                }, index * 200);
            });

            alert(`已开始下载 ${renamedFiles.length} 张重命名后的图片`);
        }
    </script>
</body>
</html>
