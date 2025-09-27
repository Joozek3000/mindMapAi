<script lang="ts">
  import { onMount, tick } from 'svelte';
  import { browser } from '$app/environment';

  type CanvasNode = {
    id: string;
    label: string;
    x: number;
    y: number;
    color?: string;
  };

  type CanvasEdge = {
    id: string;
    source: string;
    target: string;
  };

  type CanvasState = {
    nodes: CanvasNode[];
    nodeCounter: number;
    edges: CanvasEdge[];
    edgeCounter: number;
  };

  const STORAGE_KEY = 'mind-map-ai:canvas-v1';
  const COLOR_OPTIONS = ['#2563eb', '#6366f1', '#db2777', '#16a34a', '#f97316', '#0ea5e9', '#0f172a'];
  const DEFAULT_COLOR = COLOR_OPTIONS[0];

  const DEFAULT_STATE: CanvasState = {
    nodes: [
      { id: '1', label: 'Hello World', x: 250, y: 50, color: DEFAULT_COLOR },
      { id: '2', label: 'Mind Map Node', x: 100, y: 200, color: COLOR_OPTIONS[1] }
    ],
    nodeCounter: 2,
    edges: [],
    edgeCounter: 0
  };

  const FALLBACK_NODE_SIZE = { width: 160, height: 60 };
  const MAX_HISTORY = 100;

  function cloneState(state: CanvasState): CanvasState {
    return {
      nodes: state.nodes.map((node) => ({ ...node })),
      nodeCounter: state.nodeCounter,
      edges: state.edges.map((edge) => ({ ...edge })),
      edgeCounter: state.edgeCounter
    };
  }

  function loadInitialState(): CanvasState {
    if (!browser) {
      return cloneState(DEFAULT_STATE);
    }

    const stored = localStorage.getItem(STORAGE_KEY);
    if (!stored) {
      return cloneState(DEFAULT_STATE);
    }

    try {
      const parsed = JSON.parse(stored) as Partial<CanvasState>;
      if (!Array.isArray(parsed.nodes) || parsed.nodes.length === 0) {
        return cloneState(DEFAULT_STATE);
      }

      const nodes = parsed.nodes
        .map<CanvasNode | null>((node, index) => {
          if (
            !node ||
            (typeof node.id !== 'string' && typeof node.id !== 'number') ||
            typeof node.label !== 'string'
          ) {
            return null;
          }

          const x = Number(node.x);
          const y = Number(node.y);
          if (!Number.isFinite(x) || !Number.isFinite(y)) {
            return null;
          }

          return {
            id: String(node.id ?? index + 1),
            label: node.label,
            x,
            y,
            color: typeof (node as CanvasNode).color === 'string' ? (node as CanvasNode).color : undefined
          } satisfies CanvasNode;
        })
        .filter((node): node is CanvasNode => node !== null);

      if (nodes.length === 0) {
        return cloneState(DEFAULT_STATE);
      }

      const nodeIdSet = new Set(nodes.map((node) => node.id));

      const edges = Array.isArray(parsed.edges)
        ? parsed.edges
            .map<CanvasEdge | null>((edge, index) => {
              if (
                !edge ||
                (typeof edge.id !== 'string' && typeof edge.id !== 'number') ||
                typeof edge.source !== 'string' ||
                typeof edge.target !== 'string'
              ) {
                return null;
              }

              if (!nodeIdSet.has(edge.source) || !nodeIdSet.has(edge.target)) {
                return null;
              }

              return {
                id: String(edge.id ?? index + 1),
                source: edge.source,
                target: edge.target
              } satisfies CanvasEdge;
            })
            .filter((edge): edge is CanvasEdge => edge !== null)
        : [];

      const maxNodeId = Math.max(...nodes.map((node) => Number(node.id) || 0));
      const nodeCounter = Number.isFinite(parsed.nodeCounter) && parsed.nodeCounter! >= maxNodeId
        ? parsed.nodeCounter!
        : maxNodeId;

      const maxEdgeId = edges.length > 0 ? Math.max(...edges.map((edge) => Number(edge.id) || 0)) : 0;
      const edgeCounter = Number.isFinite(parsed.edgeCounter) && parsed.edgeCounter! >= maxEdgeId
        ? parsed.edgeCounter!
        : maxEdgeId;

      return {
        nodes,
        nodeCounter,
        edges,
        edgeCounter
      };
    } catch (error) {
      console.warn('Failed to parse stored canvas state', error);
      return cloneState(DEFAULT_STATE);
    }
  }

  let { nodes, nodeCounter, edges, edgeCounter } = loadInitialState();

  let canvasEl: HTMLDivElement | null = null;
  let canvasSize = { width: 1200, height: 800 };
  let zoom = 1;
  const MIN_ZOOM = 0.4;
  const MAX_ZOOM = 2.4;
  const ZOOM_STEP = 0.1;
  let translate = { x: 0, y: 0 };
  let spacePressed = false;
  let isPanning = false;
  let panStart = { x: 0, y: 0 };
  let panTranslateStart = { x: 0, y: 0 };
  let selectionMode: 'none' | 'box' = 'none';
  let selectionStart: { x: number; y: number } | null = null;
  let selectionRect: { x: number; y: number; width: number; height: number } | null = null;
  let selectionBaseIds = new Set<string>();
  let selectionAdditive = false;
  let dragState:
    | {
        id: string;
        offsetX: number;
        offsetY: number;
        groupOffsets: Record<string, { offsetX: number; offsetY: number }>;
      }
    | null = null;
  let selectedNodeId: string | null = nodes[0]?.id ?? null;
  let selectedNodeIds = new Set<string>(selectedNodeId ? [selectedNodeId] : []);
  let selectedEdgeId: string | null = null;
  let linkingFromNodeId: string | null = null;
  let editingNodeId: string | null = null;
  let editingValue = '';

  const nodeSizes = new Map<string, { width: number; height: number }>();
  let nodeSizesVersion = 0;

  let undoStack: CanvasState[] = [];
  let redoStack: CanvasState[] = [];

  function snapshot(): CanvasState {
    return cloneState({ nodes, nodeCounter, edges, edgeCounter });
  }

  function pushHistory() {
    undoStack = [snapshot(), ...undoStack].slice(0, MAX_HISTORY);
    redoStack = [];
  }

  function restoreState(state: CanvasState | undefined) {
    if (!state) return;

    nodes = state.nodes.map((node) => ({ ...node }));
    edges = state.edges.map((edge) => ({ ...edge }));
    nodeCounter = state.nodeCounter;
    edgeCounter = state.edgeCounter;

    const nodeIds = new Set(nodes.map((node) => node.id));
    if (!nodeIds.has(selectedNodeId ?? '')) {
      selectedNodeId = nodes[0]?.id ?? null;
    }
    selectedNodeIds = selectedNodeId ? new Set([selectedNodeId]) : new Set();

    const edgeIds = new Set(edges.map((edge) => edge.id));
    if (!edgeIds.has(selectedEdgeId ?? '')) {
      selectedEdgeId = null;
    }

    linkingFromNodeId = null;
    editingNodeId = null;
    editingValue = '';
    persist();
  }

  function undo() {
    const nextState = undoStack.shift();
    if (!nextState) return;
    redoStack = [snapshot(), ...redoStack].slice(0, MAX_HISTORY);
    restoreState(nextState);
  }

  function redo() {
    const nextState = redoStack.shift();
    if (!nextState) return;
    undoStack = [snapshot(), ...undoStack].slice(0, MAX_HISTORY);
    restoreState(nextState);
  }

  function setNodeSize(id: string, size: { width: number; height: number }) {
    nodeSizes.set(id, size);
    nodeSizesVersion += 1;
  }

  function getNodeSize(id: string): { width: number; height: number } {
    return nodeSizes.get(id) ?? FALLBACK_NODE_SIZE;
  }

  function persist() {
    if (!browser) return;
    const payload: CanvasState = {
      nodes,
      nodeCounter,
      edges,
      edgeCounter
    };
    localStorage.setItem(STORAGE_KEY, JSON.stringify(payload));
  }

  onMount(() => {
    if (!browser) return;

    persist();

    const updateCanvasSize = () => {
      if (!canvasEl) return;
      canvasSize = {
        width: canvasEl.clientWidth,
        height: canvasEl.clientHeight
      };
    };

    updateCanvasSize();

    const resizeObserver = new ResizeObserver(updateCanvasSize);
    if (canvasEl) {
      resizeObserver.observe(canvasEl);
    }

    return () => resizeObserver.disconnect();
  });

  function toCanvasPosition(event: MouseEvent | PointerEvent) {
    if (!canvasEl) return { x: event.clientX, y: event.clientY };

    const rect = canvasEl.getBoundingClientRect();
    const pointX = event.clientX - rect.left;
    const pointY = event.clientY - rect.top;

    return {
      x: (pointX - translate.x) / zoom,
      y: (pointY - translate.y) / zoom
    };
  }

  function createNodeAt(x: number, y: number, options?: { label?: string; color?: string }) {
    pushHistory();

    const id = String(++nodeCounter);
    const colorIndex = (Number(id) - 1) % COLOR_OPTIONS.length;
    const newNode: CanvasNode = {
      id,
      label: options?.label ?? `Node ${id}`,
      x,
      y,
      color: options?.color ?? COLOR_OPTIONS[colorIndex]
    };

    nodes = [...nodes, newNode];
    selectedNodeId = id;
    selectedNodeIds = new Set([id]);
    linkingFromNodeId = null;
    selectedEdgeId = null;
    persist();
  }

  function addNode(event: MouseEvent) {
    const position = toCanvasPosition(event);
    createNodeAt(position.x, position.y);
  }

  function setPrimarySelection(nodeId: string | null) {
    selectedNodeId = nodeId;
  }

  function updateNodeSelection(nodeId: string, opts: { additive?: boolean; toggle?: boolean } = {}) {
    const next = new Set(selectedNodeIds);

    if (opts.toggle) {
      if (next.has(nodeId)) {
        next.delete(nodeId);
        setPrimarySelection(next.size ? Array.from(next).at(-1)! : null);
      } else {
        next.add(nodeId);
        setPrimarySelection(nodeId);
      }
    } else if (opts.additive) {
      next.add(nodeId);
      setPrimarySelection(nodeId);
    } else {
      next.clear();
      next.add(nodeId);
      setPrimarySelection(nodeId);
    }

    selectedNodeIds = next;
    selectedEdgeId = null;
    linkingFromNodeId = null;
    editingNodeId = null;
  }

  function createNodeNear(nodeId: string) {
    const node = nodes.find((n) => n.id === nodeId);
    if (!node) {
      createNodeAt(200, 200);
      return;
    }

    const size = getNodeSize(nodeId);
    const offset = 40;
    createNodeAt(node.x + size.width + offset, node.y, {
      label: `${node.label} Copy`,
      color: node.color
    });
  }

  function duplicateNode(nodeId: string) {
    const node = nodes.find((n) => n.id === nodeId);
    if (!node) return;

    const offset = 30;
    createNodeAt(node.x + offset, node.y + offset, {
      label: `${node.label} Copy`,
      color: node.color
    });
  }

  function startDrag(event: PointerEvent, nodeId: string) {
    event.stopPropagation();
    if (editingNodeId === nodeId || spacePressed) return;

    const node = nodes.find((item) => item.id === nodeId);
    if (!node || !canvasEl) return;

    pushHistory();

    const additive = event.shiftKey;
    const toggle = event.metaKey || event.ctrlKey;
    if (!selectedNodeIds.has(nodeId) || (!additive && !toggle)) {
      updateNodeSelection(nodeId, { additive, toggle });
    }

    const position = toCanvasPosition(event);
    const groupOffsets: Record<string, { offsetX: number; offsetY: number }> = {};
    for (const id of selectedNodeIds) {
      const currentNode = nodes.find((n) => n.id === id);
      if (!currentNode) continue;
      groupOffsets[id] = {
        offsetX: position.x - currentNode.x,
        offsetY: position.y - currentNode.y
      };
    }

    dragState = {
      id: nodeId,
      offsetX: groupOffsets[nodeId]?.offsetX ?? 0,
      offsetY: groupOffsets[nodeId]?.offsetY ?? 0,
      groupOffsets
    };

    (event.target as HTMLElement).setPointerCapture(event.pointerId);
  }

  function handlePointerMove(event: PointerEvent, nodeId: string) {
    const state = dragState;
    if (!state || !state.groupOffsets[nodeId]) return;
    const position = toCanvasPosition(event);

    nodes = nodes.map((current) =>
      state.groupOffsets[current.id]
        ? {
            ...current,
            x: position.x - state.groupOffsets[current.id].offsetX,
            y: position.y - state.groupOffsets[current.id].offsetY
          }
        : current
    );
  }

  function handlePointerUp(event: PointerEvent, nodeId: string) {
    if (!dragState || dragState.id !== nodeId) return;

    (event.currentTarget as HTMLElement | null)?.releasePointerCapture?.(event.pointerId);
    dragState = null;
    persist();
  }

  function beginEdit(nodeId: string) {
    const node = nodes.find((item) => item.id === nodeId);
    if (!node) return;

    updateNodeSelection(nodeId);
    linkingFromNodeId = null;
    editingNodeId = nodeId;
    editingValue = node.label;

    tick().then(() => {
      if (!browser) return;
      const input = document.getElementById(`node-input-${nodeId}`) as HTMLInputElement | null;
      input?.focus();
      input?.select();
    });
  }

  function commitEdit() {
    if (!editingNodeId) return;

    pushHistory();

    const trimmed = editingValue.trim() || 'Untitled node';
    nodes = nodes.map((node) =>
      node.id === editingNodeId
        ? {
            ...node,
            label: trimmed
          }
        : node
    );

    editingNodeId = null;
    editingValue = '';
    persist();
  }

  function cancelEdit() {
    editingNodeId = null;
    editingValue = '';
  }

  function deleteNode(nodeId: string) {
    if (selectedNodeIds.has(nodeId) && selectedNodeIds.size > 1) {
      removeSelectedNodes();
      return;
    }

    pushHistory();

    nodes = nodes.filter((node) => node.id !== nodeId);
    edges = edges.filter((edge) => edge.source !== nodeId && edge.target !== nodeId);

    if (selectedNodeId === nodeId) {
      selectedNodeId = nodes[0]?.id ?? null;
      cancelEdit();
    }

    const updatedSelection = new Set(selectedNodeIds);
    updatedSelection.delete(nodeId);
    if (updatedSelection.size === 0 && selectedNodeId) {
      updatedSelection.add(selectedNodeId);
    }
    selectedNodeIds = updatedSelection;

    persist();
  }

  function getNodeColor(node: CanvasNode) {
    return node.color ?? DEFAULT_COLOR;
  }

  function getTextColor(color?: string) {
    const hex = (color ?? DEFAULT_COLOR).replace('#', '');
    if (hex.length !== 6) {
      return '#f8fafc';
    }
    const r = parseInt(hex.slice(0, 2), 16);
    const g = parseInt(hex.slice(2, 4), 16);
    const b = parseInt(hex.slice(4, 6), 16);
    const luminance = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
    return luminance > 0.65 ? '#0f172a' : '#f8fafc';
  }

  function setNodeColor(nodeId: string, color: string) {
    const node = nodes.find((n) => n.id === nodeId);
    if (!node || node.color === color) return;
    pushHistory();
    nodes = nodes.map((item) => (item.id === nodeId ? { ...item, color } : item));
    persist();
  }


  function createEdge(sourceId: string, targetId: string) {
    if (sourceId === targetId) return;

    const sourceExists = nodes.some((node) => node.id === sourceId);
    const targetExists = nodes.some((node) => node.id === targetId);

    if (!sourceExists || !targetExists) {
      return;
    }

    const exists = edges.some((edge) => edge.source === sourceId && edge.target === targetId);
    if (exists) {
      linkingFromNodeId = null;
      return;
    }

    pushHistory();

    const id = String(++edgeCounter);
    const newEdge: CanvasEdge = {
      id,
      source: sourceId,
      target: targetId
    };

    edges = [...edges, newEdge];
    selectedEdgeId = id;
    linkingFromNodeId = null;
    selectedNodeId = sourceId;
    selectedNodeIds = new Set([sourceId]);
    persist();
  }

  function deleteEdge(edgeId: string) {
    pushHistory();

    edges = edges.filter((edge) => edge.id !== edgeId);
    if (selectedEdgeId === edgeId) {
      selectedEdgeId = null;
    }
    persist();
  }

  function handleNodeKeydown(event: KeyboardEvent, nodeId: string) {
    if (event.defaultPrevented) return;

    if (event.key === 'Delete' || event.key === 'Backspace') {
      event.preventDefault();
      deleteNode(nodeId);
      return;
    }

    if (event.key === 'Enter') {
      event.preventDefault();
      beginEdit(nodeId);
      return;
    }

    if (event.key === 'Escape' && editingNodeId === nodeId) {
      event.preventDefault();
      cancelEdit();
      return;
    }
  }

  function handleCanvasKeydown(event: KeyboardEvent) {
    if (event.defaultPrevented) return;
    const target = event.target as HTMLElement | null;
    if (target && target.tagName === 'INPUT') return;

    if (event.key === ' ') {
      spacePressed = true;
      event.preventDefault();
      return;
    }

    if ((event.ctrlKey || event.metaKey) && event.key.toLowerCase() === 'z' && !event.shiftKey) {
      event.preventDefault();
      undo();
      return;
    }

    if ((event.ctrlKey || event.metaKey) && (event.key.toLowerCase() === 'y' || (event.shiftKey && event.key.toLowerCase() === 'z'))) {
      event.preventDefault();
      redo();
      return;
    }

    if ((event.key === 'c' || event.key === 'C') && selectedNodeId) {
      linkingFromNodeId = selectedNodeId;
      selectedEdgeId = null;
      event.preventDefault();
      return;
    }

    if (event.key === 'Enter' && selectedNodeId && event.shiftKey) {
      event.preventDefault();
      createNodeNear(selectedNodeId);
      return;
    }

    if ((event.key === 'd' || event.key === 'D') && selectedNodeId && (event.ctrlKey || event.metaKey)) {
      event.preventDefault();
      duplicateNode(selectedNodeId);
      return;
    }

    if (selectedNodeIds.size > 0 && !editingNodeId) {
      const step = event.shiftKey ? 1 : 10;

      if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'].includes(event.key)) {
        pushHistory();
      }

      if (event.key === 'ArrowUp') {
        event.preventDefault();
        moveSelectedNodes(0, -step);
        return;
      }

      if (event.key === 'ArrowDown') {
        event.preventDefault();
        moveSelectedNodes(0, step);
        return;
      }

      if (event.key === 'ArrowLeft') {
        event.preventDefault();
        moveSelectedNodes(-step, 0);
        return;
      }

      if (event.key === 'ArrowRight') {
        event.preventDefault();
        moveSelectedNodes(step, 0);
        return;
      }
    }

    if (event.key === 'Delete' || event.key === 'Backspace') {
      if (selectedEdgeId) {
        event.preventDefault();
        deleteEdge(selectedEdgeId);
        return;
      }
      if (selectedNodeIds.size > 0) {
        event.preventDefault();
        removeSelectedNodes();
        return;
      }
    }

    if (event.key === 'Escape') {
      linkingFromNodeId = null;
      selectedEdgeId = null;
      if (editingNodeId) {
        cancelEdit();
      }
      return;
    }
  }

  function moveSelectedNodes(dx: number, dy: number) {
    if (selectedNodeIds.size === 0) return;
    let changed = false;
    nodes = nodes.map((node) => {
      if (!selectedNodeIds.has(node.id)) return node;
      changed = true;
      return {
        ...node,
        x: node.x + dx,
        y: node.y + dy
      };
    });

    if (changed) {
      persist();
    }
  }

  function removeSelectedNodes() {
    if (selectedNodeIds.size === 0) return;
    pushHistory();

    nodes = nodes.filter((node) => !selectedNodeIds.has(node.id));
    edges = edges.filter((edge) => !selectedNodeIds.has(edge.source) && !selectedNodeIds.has(edge.target));

    selectedNodeId = nodes[0]?.id ?? null;
    selectedNodeIds = selectedNodeId ? new Set([selectedNodeId]) : new Set();
    selectedEdgeId = null;
    linkingFromNodeId = null;
    editingNodeId = null;
    editingValue = '';

    if (selectedEdgeId && !edges.some((edge) => edge.id === selectedEdgeId)) {
      selectedEdgeId = null;
    }

    persist();
  }

  function rectanglesOverlap(a: { x: number; y: number; width: number; height: number }, b: { x: number; y: number; width: number; height: number }) {
    return a.x < b.x + b.width && a.x + a.width > b.x && a.y < b.y + b.height && a.y + a.height > b.y;
  }

  function clampZoom(value: number) {
    return Math.min(MAX_ZOOM, Math.max(MIN_ZOOM, value));
  }

  function setZoom(value: number, pivotEvent?: { clientX: number; clientY: number }) {
    const nextZoom = clampZoom(value);
    if (!canvasEl) {
      zoom = nextZoom;
      return;
    }

    const rect = canvasEl.getBoundingClientRect();
    const pivotX = pivotEvent ? pivotEvent.clientX - rect.left : rect.width / 2;
    const pivotY = pivotEvent ? pivotEvent.clientY - rect.top : rect.height / 2;

    const worldX = (pivotX - translate.x) / zoom;
    const worldY = (pivotY - translate.y) / zoom;

    zoom = nextZoom;
    translate = {
      x: pivotX - worldX * zoom,
      y: pivotY - worldY * zoom
    };
  }

  function resetView() {
    zoom = 1;
    translate = { x: 0, y: 0 };
  }

  function handleWheel(event: WheelEvent) {
    if (event.ctrlKey || event.metaKey) {
      event.preventDefault();
      const direction = event.deltaY > 0 ? -1 : 1;
      setZoom(zoom + direction * ZOOM_STEP, event);
      return;
    }

    translate = {
      x: translate.x - event.deltaX,
      y: translate.y - event.deltaY
    };
  }

  function handleKeyup(event: KeyboardEvent) {
    if (event.key === ' ') {
      spacePressed = false;
      isPanning = false;
    }
  }

  function handleViewportPointerDown(event: PointerEvent) {
    if (spacePressed || event.button === 1) {
      isPanning = true;
      panStart = { x: event.clientX, y: event.clientY };
      panTranslateStart = { ...translate };
      (event.currentTarget as HTMLElement | null)?.setPointerCapture?.(event.pointerId);
      event.preventDefault();
      return;
    }

    if (event.button === 0) {
      selectionMode = 'box';
      selectionStart = toCanvasPosition(event);
      selectionRect = { x: selectionStart.x, y: selectionStart.y, width: 0, height: 0 };
      selectionBaseIds = new Set(selectedNodeIds);
      selectionAdditive = event.shiftKey || event.metaKey || event.ctrlKey;
      (event.currentTarget as HTMLElement | null)?.setPointerCapture?.(event.pointerId);
      event.preventDefault();
    }
  }

  function handleViewportPointerMove(event: PointerEvent) {
    if (isPanning) {
      translate = {
        x: panTranslateStart.x + (event.clientX - panStart.x),
        y: panTranslateStart.y + (event.clientY - panStart.y)
      };
      return;
    }

    if (selectionMode === 'box' && selectionStart) {
      const current = toCanvasPosition(event);
      const rect = {
        x: Math.min(selectionStart.x, current.x),
        y: Math.min(selectionStart.y, current.y),
        width: Math.abs(current.x - selectionStart.x),
        height: Math.abs(current.y - selectionStart.y)
      };
      selectionRect = rect;

      const hits = new Set<string>();
      for (const node of nodes) {
        const size = getNodeSize(node.id);
        if (
          rectanglesOverlap(rect, {
            x: node.x,
            y: node.y,
            width: size.width,
            height: size.height
          })
        ) {
          hits.add(node.id);
        }
      }

      const nextSelection = selectionAdditive ? new Set(selectionBaseIds) : new Set<string>();
      hits.forEach((id) => nextSelection.add(id));
      selectedNodeIds = nextSelection;
      selectedNodeId = nextSelection.size ? Array.from(nextSelection).at(-1)! : null;
      if (selectedNodeIds.size === 0 && !selectionAdditive) {
        selectedNodeId = null;
      }
      selectedEdgeId = null;
    }
  }

  function handleViewportPointerUp(event: PointerEvent) {
    if (isPanning) {
      isPanning = false;
      (event.currentTarget as HTMLElement | null)?.releasePointerCapture?.(event.pointerId);
      return;
    }

    if (selectionMode === 'box') {
      (event.currentTarget as HTMLElement | null)?.releasePointerCapture?.(event.pointerId);
      const rect = selectionRect;
      selectionMode = 'none';
      selectionStart = null;
      selectionRect = null;
      if (rect && rect.width < 3 && rect.height < 3) {
        if (selectionAdditive) {
          selectedNodeIds = new Set(selectionBaseIds);
          selectedNodeId = selectedNodeIds.size ? Array.from(selectedNodeIds).at(-1)! : null;
        } else {
          selectedNodeIds = new Set();
          selectedNodeId = null;
        }
      }

      selectionBaseIds = new Set();
      selectionAdditive = false;
    }
  }

  const nodeObserver = (node: HTMLDivElement, nodeId: string) => {
    const update = () => {
      setNodeSize(nodeId, {
        width: node.offsetWidth,
        height: node.offsetHeight
      });
    };

    update();

    const resizeObserver = new ResizeObserver(update);
    resizeObserver.observe(node);

    return {
      destroy() {
        resizeObserver.disconnect();
        nodeSizes.delete(nodeId);
        nodeSizesVersion += 1;
      }
    };
  };

  type EdgeSegment = {
    id: string;
    left: number;
    top: number;
    width: number;
    angleDeg: number;
    midX: number;
    midY: number;
    selected: boolean;
  };

  $: nodeSizesVersion;

  $: edgeSegments = edges
    .map<EdgeSegment | null>((edge) => {
      const source = nodes.find((node) => node.id === edge.source);
      const target = nodes.find((node) => node.id === edge.target);

      if (!source || !target) {
        return null;
      }

      const sourceSize = getNodeSize(edge.source);
      const targetSize = getNodeSize(edge.target);

      const x1 = source.x + sourceSize.width / 2;
      const y1 = source.y + sourceSize.height / 2;
      const x2 = target.x + targetSize.width / 2;
      const y2 = target.y + targetSize.height / 2;

      const dx = x2 - x1;
      const dy = y2 - y1;
      const distance = Math.hypot(dx, dy);
      const angleDeg = (Math.atan2(dy, dx) * 180) / Math.PI;

      return {
        id: edge.id,
        left: x1,
        top: y1,
        width: distance,
        angleDeg,
        midX: x1 + dx / 2,
        midY: y1 + dy / 2,
        selected: edge.id === selectedEdgeId
      } satisfies EdgeSegment;
    })
    .filter((segment): segment is EdgeSegment => segment !== null);
</script>

<svelte:window onkeydown={handleCanvasKeydown} onkeyup={handleKeyup} />

<div class="canvas">
  <div class="canvas__toolbar">
    <button type="button" class="toolbar__button" title="Zoom out" onclick={() => setZoom(zoom - ZOOM_STEP)}>-</button>
    <span class="toolbar__value">{Math.round(zoom * 100)}%</span>
    <button type="button" class="toolbar__button" title="Zoom in" onclick={() => setZoom(zoom + ZOOM_STEP)}>+</button>
    <button type="button" class="toolbar__button" title="Reset view" onclick={resetView}>Reset</button>
  </div>

  <div
    class="canvas__viewport"
    bind:this={canvasEl}
    role="application"
    aria-label="Mind map canvas"
    ondblclick={addNode}
    onwheel={handleWheel}
    onpointerdown={handleViewportPointerDown}
    onpointermove={handleViewportPointerMove}
    onpointerup={handleViewportPointerUp}
    onpointerleave={handleViewportPointerUp}
  >
    <div
      class="canvas__inner"
      style={`transform: translate(${translate.x}px, ${translate.y}px) scale(${zoom}); transform-origin: 0 0;`}
    >
      {#if canvasSize.width > 0 && canvasSize.height > 0}
        <div class="canvas__edge-layer">
          {#each edgeSegments as segment}
            <div
              class="edge"
              class:edge--selected={segment.selected}
              role="button"
              tabindex="0"
              style={`
                transform: translate(${segment.left}px, ${segment.top}px) rotate(${segment.angleDeg}deg);
                width: ${segment.width}px;
              `}
              onpointerdown={(event) => event.stopPropagation()}
              onclick={(event) => {
                event.stopPropagation();
                selectedEdgeId = segment.id;
                selectedNodeId = null;
                selectedNodeIds = new Set();
            linkingFromNodeId = null;
          }}
              onkeydown={(event) => {
                if (event.key === 'Enter' || event.key === ' ') {
                  event.preventDefault();
                  selectedEdgeId = segment.id;
                  selectedNodeId = null;
                  linkingFromNodeId = null;
                }
              }}
            ></div>
          {/each}

          {#each edgeSegments as segment}
            <button
              class="edge__delete"
              class:edge__delete--visible={segment.selected}
              type="button"
              style={`transform: translate(${segment.midX}px, ${segment.midY}px);`}
              aria-label="Delete edge"
              onclick={(event) => {
                event.stopPropagation();
                deleteEdge(segment.id);
              }}
            >
              ×
            </button>
          {/each}
        </div>
      {/if}

      {#if selectionRect && (selectionRect.width > 2 || selectionRect.height > 2)}
        <div
          class="selection-rect"
          style={`transform: translate(${selectionRect.x}px, ${selectionRect.y}px); width: ${selectionRect.width}px; height: ${selectionRect.height}px;`}
        ></div>
      {/if}

      {#each nodes as node (node.id)}
        <div
          class="node"
      class:node--selected={selectedNodeIds.has(node.id)}
          class:node--editing={node.id === editingNodeId}
          class:node--link-source={node.id === linkingFromNodeId}
          class:node--link-target={linkingFromNodeId && linkingFromNodeId !== node.id}
          role="button"
          tabindex="0"
          style={`transform: translate(${node.x}px, ${node.y}px); --node-color: ${getNodeColor(node)}; --node-text: ${getTextColor(getNodeColor(node))};`}
          use:nodeObserver={node.id}
          onpointerdown={(event) => startDrag(event, node.id)}
          onpointermove={(event) => handlePointerMove(event, node.id)}
          onpointerup={(event) => handlePointerUp(event, node.id)}
          onpointercancel={(event) => handlePointerUp(event, node.id)}
      onfocus={() => updateNodeSelection(node.id)}
          onclick={(event) => {
        if (linkingFromNodeId && linkingFromNodeId !== node.id) {
          event.stopPropagation();
          createEdge(linkingFromNodeId, node.id);
        } else {
          const additive = event.shiftKey;
          const toggle = event.metaKey || event.ctrlKey;
          updateNodeSelection(node.id, { additive: toggle ? false : additive, toggle });
        }
          }}
          onkeydown={(event) => handleNodeKeydown(event, node.id)}
          ondblclick={(event) => {
            event.stopPropagation();
            beginEdit(node.id);
          }}
      >
        {#if editingNodeId === node.id}
          <input
            id={`node-input-${node.id}`}
            class="node__input"
              bind:value={editingValue}
              onblur={commitEdit}
              onkeydown={(event) => {
                if (event.key === 'Enter') {
                  event.preventDefault();
                  commitEdit();
                } else if (event.key === 'Escape') {
                  event.preventDefault();
                  cancelEdit();
                }
              }}
            />
        {:else}
            <span class="node__label">{node.label}</span>
            <button
              class="node__delete"
              type="button"
              aria-label={`Delete ${node.label}`}
              onclick={(event) => {
                event.stopPropagation();
                deleteNode(node.id);
              }}
            >
              ×
            </button>

            {#if node.id === selectedNodeId && editingNodeId !== node.id}
              <div class="node__toolbar">
                {#each COLOR_OPTIONS as color}
                  <button
                    type="button"
                    class="node__swatch"
                    class:node__swatch--active={color === getNodeColor(node)}
                    style={`background: ${color};`}
                    aria-label={`Set ${node.label} color to ${color}`}
                    onclick={(event) => {
                      event.stopPropagation();
                      setNodeColor(node.id, color);
                    }}
                  ></button>
                {/each}
              </div>
            {/if}
        {/if}
      </div>
    {/each}
  </div>
</div>
</div>

<style>
  .canvas {
    position: relative;
    width: 100%;
    height: 100%;
    background: linear-gradient(180deg, #f8fafc 0%, #eef2f8 100%);
    border-radius: 0.75rem;
    border: 1px solid rgba(15, 23, 42, 0.08);
    overflow: hidden;
  }

  .canvas__toolbar {
    position: absolute;
    top: 0.75rem;
    right: 0.75rem;
    display: flex;
    align-items: center;
    gap: 0.5rem;
    background: rgba(15, 23, 42, 0.75);
    color: #f8fafc;
    padding: 0.35rem 0.6rem;
    border-radius: 999px;
    box-shadow: 0 10px 20px rgba(15, 23, 42, 0.25);
    pointer-events: auto;
    z-index: 20;
  }

  .toolbar__button {
    border: none;
    background: rgba(248, 250, 252, 0.15);
    color: inherit;
    padding: 0.2rem 0.6rem;
    border-radius: 999px;
    font-size: 0.85rem;
    cursor: pointer;
    transition: background 120ms ease;
  }

  .toolbar__button:hover,
  .toolbar__button:focus-visible {
    background: rgba(248, 250, 252, 0.35);
    outline: none;
  }

  .toolbar__value {
    font-size: 0.9rem;
    font-weight: 600;
    min-width: 3ch;
    text-align: center;
  }

  .canvas__viewport {
    position: absolute;
    inset: 0;
    overflow: hidden;
    cursor: grab;
  }

  .canvas__viewport:active {
    cursor: grabbing;
  }

  .canvas__inner {
    position: absolute;
    inset: 0;
    transform-origin: 0 0;
  }

  .canvas__edge-layer {
    position: absolute;
    inset: 0;
    pointer-events: none;
  }

  .edge {
    position: absolute;
    top: 0;
    left: 0;
    height: 3px;
    background: rgba(15, 23, 42, 0.25);
    border-radius: 999px;
    transform-origin: 0 50%;
    pointer-events: auto;
    transition: background 120ms ease, height 120ms ease;
    outline: none;
  }

  .edge:hover,
  .edge:focus-visible {
    background: rgba(37, 99, 235, 0.65);
    height: 4px;
  }

  .edge--selected {
    background: rgba(37, 99, 235, 0.85);
    height: 5px;
  }

  .edge__delete {
    position: absolute;
    top: 0;
    left: 0;
    transform: translate(-50%, -50%);
    width: 1.75rem;
    height: 1.75rem;
    border: none;
    border-radius: 999px;
    background: rgba(15, 23, 42, 0.6);
    color: #f8fafc;
    font-size: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    opacity: 0;
    transition: opacity 120ms ease;
    pointer-events: auto;
  }

  .edge__delete:hover {
    background: rgba(37, 99, 235, 0.85);
  }

  .edge__delete--visible,
  .edge__delete:focus-visible {
    opacity: 1;
  }

  .selection-rect {
    position: absolute;
    top: 0;
    left: 0;
    border: 2px dashed rgba(59, 130, 246, 0.6);
    background: rgba(59, 130, 246, 0.15);
    border-radius: 0.25rem;
    pointer-events: none;
  }

  .node {
    position: absolute;
    top: 0;
    left: 0;
    min-width: 160px;
    padding: 0.85rem 1.1rem 1.2rem;
    background: var(--node-color);
    color: var(--node-text);
    border-radius: 0.75rem;
    box-shadow: 0 10px 20px rgba(15, 23, 42, 0.15);
    cursor: grab;
    user-select: none;
    transition: box-shadow 120ms ease, transform 120ms ease;
    outline: none;
  }

  .node:active {
    cursor: grabbing;
    box-shadow: 0 16px 32px rgba(15, 23, 42, 0.25);
  }

  .node:focus-visible {
    outline: 3px solid rgba(226, 232, 240, 0.85);
    outline-offset: 2px;
  }

  .node--selected {
    box-shadow: 0 16px 32px rgba(37, 99, 235, 0.4), 0 0 0 2px rgba(37, 99, 235, 0.3);
  }

  .node--editing {
    cursor: text;
    background: #eef2ff;
    color: #0f172a;
  }

  .node--link-source {
    box-shadow: 0 16px 32px rgba(59, 130, 246, 0.45), 0 0 0 2px rgba(59, 130, 246, 0.75);
  }

  .node--link-target {
    box-shadow: 0 16px 32px rgba(59, 130, 246, 0.25), 0 0 0 2px rgba(59, 130, 246, 0.35);
  }

  .node__label {
    display: inline-block;
    pointer-events: none;
  }

  .node__delete {
    position: absolute;
    top: 0.4rem;
    right: 0.4rem;
    width: 1.5rem;
    height: 1.5rem;
    border: none;
    border-radius: 999px;
    background: rgba(15, 23, 42, 0.35);
    color: #f8fafc;
    font-size: 1rem;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    opacity: 0;
    transition: opacity 120ms ease;
  }

  .node:hover .node__delete,
  .node:focus-within .node__delete,
  .node--selected .node__delete {
    opacity: 1;
  }

  .node__input {
    width: 100%;
    border: none;
    border-radius: 0.5rem;
    padding: 0.5rem 0.75rem;
    font: inherit;
    color: #0f172a;
    background: #f8fafc;
    box-shadow: inset 0 0 0 2px rgba(37, 99, 235, 0.35);
  }

  .node__input:focus {
    outline: none;
    box-shadow: inset 0 0 0 2px rgba(37, 99, 235, 0.6);
  }

  .node__toolbar {
    margin-top: 0.75rem;
    display: flex;
    gap: 0.25rem;
    align-items: center;
    pointer-events: auto;
  }

  .node__swatch {
    width: 1.05rem;
    height: 1.05rem;
    border-radius: 999px;
    border: 2px solid rgba(248, 250, 252, 0.25);
    cursor: pointer;
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.2);
    transition: transform 120ms ease, border-color 120ms ease;
  }

  .node__swatch:hover,
  .node__swatch:focus-visible {
    transform: translateY(-1px) scale(1.05);
    border-color: rgba(248, 250, 252, 0.6);
    outline: none;
  }

  .node__swatch--active {
    border-color: rgba(248, 250, 252, 0.95);
  }

</style>
