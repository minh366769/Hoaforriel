# Hoaforriel
Hoaforriel
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Diễn Đàn Báo Chí & Chia Sẻ Chủ Đề</title>
    <style>
        :root {
            --primary: #1a56db;
            --primary-hover: #1e429f;
            --bg-body: #f3f4f6;
            --bg-card: #ffffff;
            --text-main: #111827;
            --text-muted: #6b7280;
            --border: #e5e7eb;
            --success: #059669;
            --warning: #d97706;
            --danger: #dc2626;
            --sidebar-width: 300px;
        }

        * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif; }
        body { background-color: var(--bg-body); color: var(--text-main); line-height: 1.6; overflow-x: hidden; }

        /* HEADER / NAVIGATION */
        header {
            background: var(--bg-card);
            border-bottom: 2px solid var(--text-main);
            position: sticky;
            top: 0;
            z-index: 100;
            padding: 12px 20px;
            display: flex;
            align-items: center;
            justify-content: space-between;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
        }

        .header-left { display: flex; align-items: center; gap: 15px; }
        .hamburger-btn {
            background: none; border: 1px solid var(--border); border-radius: 6px;
            padding: 8px 10px; cursor: pointer; font-size: 20px; display: flex; align-items: center;
        }
        .hamburger-btn:hover { background: var(--bg-body); }
        .brand { font-family: Georgia, 'Times New Roman', serif; font-size: 24px; font-weight: 900; letter-spacing: -0.5px; cursor: pointer; }
        .brand span { color: var(--primary); }

        .header-right { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
        .role-switcher {
            padding: 6px 10px; border-radius: 6px; border: 1px solid var(--primary);
            background: #eff6ff; color: var(--primary); font-weight: 600; font-size: 13px; cursor: pointer;
        }

        /* BUTTONS */
        .btn {
            padding: 8px 14px; border-radius: 6px; border: none; font-weight: 600;
            font-size: 14px; cursor: pointer; transition: 0.2s; display: inline-flex; align-items: center; gap: 6px;
        }
        .btn-primary { background: var(--primary); color: white; }
        .btn-primary:hover { background: var(--primary-hover); }
        .btn-outline { background: white; border: 1px solid var(--border); color: var(--text-main); }
        .btn-outline:hover { background: var(--bg-body); }
        .btn-success { background: var(--success); color: white; }
        .btn-danger { background: var(--danger); color: white; }
        .btn-sm { padding: 4px 10px; font-size: 12px; }

        /* SIDEBAR (THANG 3 GẠCH) */
        .sidebar-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.5); z-index: 199;
            display: none; opacity: 0; transition: opacity 0.3s;
        }
        .sidebar-overlay.active { display: block; opacity: 1; }
        .sidebar {
            position: fixed; top: 0; left: calc(-1 * var(--sidebar-width)); width: var(--sidebar-width);
            height: 100vh; background: var(--bg-card); z-index: 200; transition: left 0.3s ease;
            display: flex; flex-direction: column; border-right: 1px solid var(--border);
        }
        .sidebar.active { left: 0; }
        .sidebar-header {
            padding: 16px 20px; border-bottom: 1px solid var(--border);
            display: flex; justify-content: space-between; align-items: center; font-weight: bold;
        }
        .sidebar-content { padding: 16px; overflow-y: auto; flex: 1; display: flex; flex-direction: column; gap: 20px; }
        .sidebar-section h4 {
            font-size: 12px; text-transform: uppercase; color: var(--text-muted);
            letter-spacing: 0.5px; margin-bottom: 10px; border-bottom: 1px solid var(--border); padding-bottom: 4px;
        }
        .sidebar-list { list-style: none; display: flex; flex-direction: column; gap: 8px; }
        .sidebar-item {
            padding: 8px 10px; border-radius: 6px; background: var(--bg-body); font-size: 13px;
            cursor: pointer; display: flex; justify-content: space-between; align-items: center;
        }
        .sidebar-item:hover { background: #e5e7eb; }

        /* MAIN LAYOUT */
        .container { max-width: 1100px; margin: 20px auto; padding: 0 16px; }
        .status-banner {
            background: #fef3c7; border-left: 4px solid var(--warning); padding: 10px 16px;
            border-radius: 6px; margin-bottom: 20px; font-size: 14px; display: flex; justify-content: space-between; align-items: center;
        }

        /* NEWSPAPER GRID */
        .news-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 20px; }
        .article-card {
            background: var(--bg-card); border-radius: 8px; border: 1px solid var(--border);
            overflow: hidden; display: flex; flex-direction: column; transition: transform 0.2s, box-shadow 0.2s;
        }
        .article-card:hover { transform: translateY(-2px); box-shadow: 0 10px 15px -3px rgba(0,0,0,0.1); }
        .article-card.featured { grid-column: 1 / -1; display: grid; grid-template-columns: 1.2fr 1fr; }
        @media (max-width: 768px) { .article-card.featured { grid-template-columns: 1fr; } }

        .article-img { width: 100%; height: 200px; object-fit: cover; background: #e5e7eb; }
        .article-card.featured .article-img { height: 100%; min-height: 260px; }
        .article-body { padding: 18px; display: flex; flex-direction: column; flex: 1; }
        .article-meta { font-size: 12px; color: var(--text-muted); margin-bottom: 8px; display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
        .badge { padding: 2px 8px; border-radius: 12px; font-size: 11px; font-weight: 600; }
        .badge-cat { background: #e0e7ff; color: var(--primary); }
        .badge-pending { background: #fef3c7; color: var(--warning); }
        .badge-approved { background: #d1fae5; color: var(--success); }

        .article-title {
            font-family: Georgia, serif; font-size: 20px; font-weight: 700; margin-bottom: 10px;
            cursor: pointer; color: var(--text-main);
        }
        .article-title:hover { color: var(--primary); }
        .article-excerpt { font-size: 14px; color: #4b5563; margin-bottom: 15px; flex: 1; display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
        .article-footer { border-top: 1px solid var(--border); padding-top: 12px; display: flex; justify-content: space-between; align-items: center; font-size: 13px; color: var(--text-muted); }

        /* SINGLE TOPIC VIEW (ĐỌC BÀI & BÌNH LUẬN RIÊNG) */
        .single-view { background: var(--bg-card); border-radius: 8px; border: 1px solid var(--border); padding: 24px; max-width: 820px; margin: 0 auto; }
        .single-title { font-family: Georgia, serif; font-size: 32px; line-height: 1.3; margin: 12px 0; }
        .single-content { font-size: 17px; line-height: 1.8; color: #1f2937; margin: 20px 0; white-space: pre-wrap; }
        .comment-section { margin-top: 32px; border-top: 2px solid var(--border); padding-top: 20px; }
        .comment-box { display: flex; flex-direction: column; gap: 10px; margin-bottom: 20px; }
        .comment-item { background: var(--bg-body); padding: 12px 16px; border-radius: 8px; margin-bottom: 10px; }
        .comment-author { font-weight: 700; font-size: 13px; margin-bottom: 4px; display: flex; justify-content: space-between; }

        /* EDITOR & AI PANEL */
        .editor-container { background: var(--bg-card); border-radius: 8px; border: 1px solid var(--border); padding: 24px; max-width: 850px; margin: 0 auto; }
        .form-group { margin-bottom: 16px; }
        .form-group label { display: block; font-weight: 600; font-size: 14px; margin-bottom: 6px; }
        .form-control {
            width: 100%; padding: 10px 12px; border: 1px solid var(--border); border-radius: 6px;
            font-size: 15px; transition: border 0.2s;
        }
        .form-control:focus { outline: none; border-color: var(--primary); }
        textarea.form-control { min-height: 220px; resize: vertical; }

        .ai-box {
            background: #f8fafc; border: 1px solid #cbd5e1; border-radius: 8px; padding: 16px; margin-top: 20px;
        }
        .ai-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; flex-wrap: wrap; gap: 8px; }
        .ai-actions { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 12px; }
        .ai-output {
            background: white; border: 1px solid var(--border); border-radius: 6px; padding: 12px;
            font-size: 14px; white-space: pre-wrap; min-height: 60px; color: #334155;
        }

        /* EDITOR PRIVATE CHAT WIDGET */
        .chat-widget {
            position: fixed; bottom: 20px; right: 20px; width: 320px; background: var(--bg-card);
            border: 1px solid var(--border); border-radius: 10px; box-shadow: 0 10px 25px rgba(0,0,0,0.15);
            z-index: 150; display: flex; flex-direction: column; overflow: hidden;
        }
        .chat-header {
            background: var(--primary); color: white; padding: 12px 16px; font-weight: 600;
            display: flex; justify-content: space-between; align-items: center; cursor: pointer;
        }
        .chat-body { height: 260px; overflow-y: auto; padding: 12px; display: flex; flex-direction: column; gap: 8px; background: #f9fafb; }
        .chat-msg { padding: 8px 12px; border-radius: 8px; font-size: 13px; max-width: 85%; background: white; border: 1px solid var(--border); }
