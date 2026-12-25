<script setup lang="ts">
import { computed, onMounted, onUnmounted, ref, watch } from 'vue';
import cytoscape, { type Core, type ElementDefinition } from 'cytoscape';
import dagre from 'cytoscape-dagre';
import { Button, Message, ProgressSpinner, Tag } from 'primevue';
import { useI18n } from 'vue-i18n';
import type ApiClient from '../modules/api';
import type { CentralNetworkMember, NodePeerInfo, NodeRouteInfo, TemporaryPeer } from '../modules/api';

cytoscape.use(dagre);

const props = defineProps<{
    api: ApiClient;
    networkId: string;
    members: CentralNetworkMember[];
    temporaryPeers: TemporaryPeer[];
}>();

const { t } = useI18n();

interface Snapshot {
    member: CentralNetworkMember;
    routes: NodeRouteInfo[];
    peers: NodePeerInfo[];
}

interface GraphNode {
    id: string;
    peerId?: number;
    hostname: string;
    ipv4?: string;
    online: boolean;
    temporary: boolean;
    allowRelay: boolean;
    version?: string;
}

interface GraphEdge {
    id: string;
    source: string;
    target: string;
    kind: 'physical' | 'route';
    label: string;
    data: Record<string, any>;
}

interface RouteSummary {
    targetId: string;
    targetHostname: string;
    cost: number;
    pathLatency: number;
    nextHopHostname?: string;
    path: string[];
    incomplete: boolean;
}

const container = ref<HTMLDivElement | null>(null);
const snapshots = ref<Snapshot[]>([]);
const graphNodes = ref<GraphNode[]>([]);
const routeSummaries = ref<RouteSummary[]>([]);
const activeNodeId = ref<string | null>(null);
const loading = ref(true);
const error = ref<string | undefined>(undefined);

let cy: Core | null = null;
let pollTimer: number | undefined;
let resizeObserver: ResizeObserver | undefined;
let inFlight = false;

const activeNode = computed(() => graphNodes.value.find(node => node.id === activeNodeId.value));

const ipv4ToString = (addr?: NodeRouteInfo['ipv4_addr'] | null) => {
    const value = addr?.address?.addr;
    return value != null
        ? [24, 16, 8, 0].map(shift => (value >> shift) & 0xff).join('.')
        : '';
};

const formatLatency = (latencyMs?: number) => latencyMs == null ? '—' : `${Math.round(latencyMs)} ms`;

const memberName = (member: CentralNetworkMember) =>
    member.hostname_override || member.hostname || member.alias || member.device_id;

const memberIp = (member: CentralNetworkMember) =>
    member.runtime_virtual_ipv4 || member.virtual_ipv4 || member.allocated_ipv4 || undefined;

const buildGraph = () => {
    const nodeMap = new Map<string, GraphNode>();
    const peerMeta = new Map<number, { hostname?: string; ipv4?: string; version?: string }>();

    const ensureNode = (id: string, patch: Partial<GraphNode>) => {
        const existing = nodeMap.get(id);
        if (existing) {
            if (patch.hostname && (!existing.hostname || existing.hostname.startsWith('#'))) {
                existing.hostname = patch.hostname;
            }
            if (patch.ipv4 && !existing.ipv4) existing.ipv4 = patch.ipv4;
            if (patch.version && !existing.version) existing.version = patch.version;
            if (patch.peerId != null) existing.peerId = patch.peerId;
            if (patch.online === true) existing.online = true;
            if (patch.temporary) existing.temporary = true;
            if (patch.allowRelay) existing.allowRelay = true;
            return existing;
        }
        const node: GraphNode = {
            id,
            peerId: patch.peerId,
            hostname: patch.hostname ?? id,
            ipv4: patch.ipv4,
            online: patch.online ?? false,
            temporary: patch.temporary ?? false,
            allowRelay: patch.allowRelay ?? false,
            version: patch.version,
        };
        nodeMap.set(id, node);
        return node;
    };

    for (const snapshot of snapshots.value) {
        for (const route of snapshot.routes) {
            const meta = peerMeta.get(route.peer_id) ?? {};
            if (route.hostname) meta.hostname = route.hostname;
            const ip = ipv4ToString(route.ipv4_addr);
            if (ip) meta.ipv4 = ip;
            if (route.version) meta.version = route.version;
            peerMeta.set(route.peer_id, meta);
        }
    }
    for (const peer of props.temporaryPeers ?? []) {
        const meta = peerMeta.get(peer.peer_id) ?? {};
        if (peer.hostname) meta.hostname = peer.hostname;
        if (peer.ipv4) meta.ipv4 = peer.ipv4;
        if (peer.version) meta.version = peer.version;
        peerMeta.set(peer.peer_id, meta);
    }

    const memberNodeId = new Map<string, string>();
    for (const member of props.members ?? []) {
        const snapshot = snapshots.value.find(item => item.member.device_id === member.device_id);
        let peerId: number | undefined;
        if (snapshot) {
            const self = snapshot.routes.find(route => route.cost === 0)
                ?? snapshot.routes.find(route => route.hostname === member.hostname_override || route.hostname === member.hostname);
            if (self) peerId = self.peer_id;
        }
        if (peerId == null) {
            const names = [member.hostname_override, member.hostname, member.alias]
                .filter((value): value is string => !!value)
                .map(value => value.toLowerCase());
            const ips = [member.runtime_virtual_ipv4, member.virtual_ipv4, member.allocated_ipv4]
                .filter((value): value is string => !!value)
                .map(value => value.split('/')[0]);
            for (const [candidateId, meta] of peerMeta) {
                if (meta.hostname && names.includes(meta.hostname.toLowerCase())) {
                    peerId = candidateId;
                    break;
                }
                if (meta.ipv4 && ips.includes(meta.ipv4.split('/')[0])) {
                    peerId = candidateId;
                    break;
                }
            }
        }
        const nodeId = peerId != null ? `peer:${peerId}` : `member:${member.device_id}`;
        memberNodeId.set(member.device_id, nodeId);
        const meta = peerId != null ? peerMeta.get(peerId) : undefined;
        ensureNode(nodeId, {
            peerId,
            hostname: memberName(member) || meta?.hostname || member.device_id,
            ipv4: memberIp(member) || meta?.ipv4,
            online: member.online,
            temporary: member.temporary === true,
            allowRelay: member.allow_relay === true,
            version: member.version ?? meta?.version,
        });
    }

    for (const peer of props.temporaryPeers ?? []) {
        ensureNode(`peer:${peer.peer_id}`, {
            peerId: peer.peer_id,
            hostname: peer.hostname || `#${peer.peer_id}`,
            ipv4: peer.ipv4 ?? undefined,
            online: true,
            temporary: true,
            version: peer.version ?? undefined,
        });
    }

    for (const [peerId, meta] of peerMeta) {
        ensureNode(`peer:${peerId}`, {
            peerId,
            hostname: meta.hostname || `#${peerId}`,
            ipv4: meta.ipv4,
            online: true,
            version: meta.version,
        });
    }

    const routesBySource = new Map<string, NodeRouteInfo[]>();
    for (const snapshot of snapshots.value) {
        const sourceId = memberNodeId.get(snapshot.member.device_id);
        if (sourceId) routesBySource.set(sourceId, snapshot.routes);
    }

    const physical = new Map<string, {
        source: string;
        target: string;
        tunnels: Set<string>;
        latency?: number;
        loss?: number;
        rx?: number;
        tx?: number;
        count: number;
    }>();
    for (const snapshot of snapshots.value) {
        const sourceId = memberNodeId.get(snapshot.member.device_id);
        if (!sourceId) continue;
        for (const peer of snapshot.peers) {
            const targetId = `peer:${peer.peer_id}`;
            if (targetId === sourceId) continue;
            const meta = peerMeta.get(peer.peer_id);
            ensureNode(targetId, {
                peerId: peer.peer_id,
                hostname: meta?.hostname || `#${peer.peer_id}`,
                ipv4: meta?.ipv4,
                online: true,
            });
            for (const conn of peer.conns ?? []) {
                if (conn.is_closed) continue;
                const key = [sourceId, targetId].sort().join('|');
                let edge = physical.get(key);
                if (!edge) {
                    edge = { source: sourceId, target: targetId, tunnels: new Set(), count: 0 };
                    physical.set(key, edge);
                }
                if (conn.tunnel?.tunnel_type) edge.tunnels.add(conn.tunnel.tunnel_type);
                const latency = conn.stats?.latency_us ? conn.stats.latency_us / 1000 : undefined;
                if (latency != null && (edge.latency == null || latency < edge.latency)) edge.latency = latency;
                if (conn.loss_rate != null && (edge.loss == null || conn.loss_rate > edge.loss)) edge.loss = conn.loss_rate;
                if (conn.stats?.rx_bytes != null) edge.rx = (edge.rx ?? 0) + conn.stats.rx_bytes;
                if (conn.stats?.tx_bytes != null) edge.tx = (edge.tx ?? 0) + conn.stats.tx_bytes;
                edge.count++;
            }
        }
    }

    const edges: GraphEdge[] = [];
    for (const [key, edge] of physical) {
        const tunnel = [...edge.tunnels].join('/') || '—';
        edges.push({
            id: `phys:${key}`,
            source: edge.source,
            target: edge.target,
            kind: 'physical',
            label: `${tunnel}${edge.latency != null ? ` ${Math.round(edge.latency)}ms` : ''}`,
            data: {
                kind: 'physical',
                tunnel,
                latencyMs: edge.latency,
                lossRate: edge.loss,
                rxBytes: edge.rx,
                txBytes: edge.tx,
                connCount: edge.count,
            },
        });
    }

    const activeId = activeNodeId.value && nodeMap.has(activeNodeId.value) ? activeNodeId.value : null;
    const activeRoutes: RouteSummary[] = [];
    if (activeId) {
        const sourceRoutes = routesBySource.get(activeId) ?? [];
        const sourcePeerId = nodeMap.get(activeId)?.peerId;
        for (const route of sourceRoutes) {
            if (route.peer_id === sourcePeerId || route.cost <= 0) continue;
            const targetId = `peer:${route.peer_id}`;
            if (!nodeMap.has(targetId) || targetId === activeId) continue;

            const path = [activeId];
            let currentId = activeId;
            let currentRoute: NodeRouteInfo | undefined = route;
            let incomplete = false;
            for (let guard = 0; guard < 12; guard++) {
                if (!currentRoute) {
                    incomplete = true;
                    break;
                }
                if (currentRoute.cost <= 1) {
                    if (currentId !== targetId) path.push(targetId);
                    break;
                }
                const nextPeerId: number = currentRoute.next_hop_peer_id;
                if (!nextPeerId) {
                    incomplete = true;
                    break;
                }
                const nextId: string = `peer:${nextPeerId}`;
                if (nextId === currentId || path.includes(nextId)) {
                    incomplete = true;
                    break;
                }
                path.push(nextId);
                if (nextId === targetId) break;
                const nextRoute: NodeRouteInfo | undefined = routesBySource.get(nextId)?.find(item => item.peer_id === route.peer_id);
                if (!nextRoute) {
                    incomplete = true;
                    break;
                }
                currentId = nextId;
                currentRoute = nextRoute;
            }
            if (path.length < 2) continue;

            const targetHostname = nodeMap.get(targetId)?.hostname ?? route.hostname;
            const nextHopHostname = path.length > 1 ? nodeMap.get(path[1])?.hostname : undefined;
            activeRoutes.push({
                targetId,
                targetHostname,
                cost: route.cost,
                pathLatency: route.path_latency,
                nextHopHostname,
                path,
                incomplete,
            });

            const direct = route.cost === 1;
            for (let index = 0; index < path.length - 1; index++) {
                edges.push({
                    id: `route:${activeId}:${targetId}:${index}`,
                    source: path[index],
                    target: path[index + 1],
                    kind: 'route',
                    label: '',
                    data: {
                        kind: 'route',
                        direct,
                        targetHostname,
                        nextHopHostname,
                        cost: route.cost,
                        pathLatency: route.path_latency,
                        incomplete,
                        path: path.map(id => nodeMap.get(id)?.hostname ?? id),
                    },
                });
            }
        }
    }

    return { nodes: [...nodeMap.values()], edges, activeId, activeRoutes };
};

const isDarkMode = () => document.documentElement.classList.contains('app-dark');

const buildGraphStyle = (dark: boolean): any[] => {
    const textColor = dark ? '#e2e8f0' : '#0f172a';
    const edgeTextColor = dark ? '#cbd5e1' : '#334155';
    const labelBackground = dark ? '#0f172a' : '#ffffff';
    const nodeBorder = dark ? '#0f172a' : '#ffffff';
    const green = dark ? '#22c55e' : '#16a34a';
    const orange = dark ? '#f59e0b' : '#d97706';

    return [
        {
            selector: 'node',
            style: {
                'background-color': '#64748b',
                'label': 'data(label)',
                'color': textColor,
                'font-size': 11,
                'text-valign': 'bottom',
                'text-halign': 'center',
                'text-margin-y': 6,
                'text-wrap': 'wrap',
                'text-max-width': '160px',
                'width': 30,
                'height': 30,
                'border-width': 2,
                'border-color': nodeBorder,
                'overlay-opacity': 0,
            },
        },
        { selector: 'node.online', style: { 'background-color': green } },
        { selector: 'node.offline', style: { 'background-color': '#475569', 'border-color': '#64748b', 'opacity': 0.7 } },
        { selector: 'node.temporary', style: { 'border-color': orange, 'border-width': 3 } },
        { selector: 'node.relay', style: { 'shape': 'round-rectangle' } },
        { selector: 'node.active', style: { 'border-color': textColor, 'border-width': 4, 'width': 38, 'height': 38, 'z-index': 10 } },
        { selector: 'node.dimmed', style: { 'opacity': 0.35 } },
        {
            selector: 'edge',
            style: {
                'width': 2,
                'line-color': green,
                'target-arrow-color': green,
                'curve-style': 'straight',
                'label': 'data(label)',
                'font-size': 10,
                'color': edgeTextColor,
                'text-background-color': labelBackground,
                'text-background-opacity': 0.92,
                'text-background-padding': '3px',
                'text-wrap': 'wrap',
                'text-max-width': '180px',
                'text-rotation': 'autorotate',
                'overlay-opacity': 0,
            },
        },
        { selector: 'edge.physical', style: { 'line-color': green, 'target-arrow-shape': 'none', 'width': 2 } },
        {
            selector: 'edge.route',
            style: {
                'line-color': orange,
                'target-arrow-color': orange,
                'line-style': 'dashed',
                'target-arrow-shape': 'triangle',
                'width': 2.5,
                'curve-style': 'unbundled-bezier',
                'control-point-distances': 36,
                'control-point-weights': 0.5,
            },
        },
        { selector: 'edge.route.direct', style: { 'line-color': green, 'target-arrow-color': green, 'line-style': 'solid' } },
        { selector: 'edge.dimmed', style: { 'opacity': 0.15 } },
        { selector: 'edge.hidden', style: { 'display': 'none' } },
    ];
};

let themeObserver: MutationObserver | undefined;

const initCytoscape = () => {
    if (!container.value || cy) return;
    cy = cytoscape({
        container: container.value,
        elements: [],
        style: buildGraphStyle(isDarkMode()),
        layout: { name: 'preset' },
        wheelSensitivity: 0.2,
        minZoom: 0.3,
        maxZoom: 2.5,
    });
    cy.on('tap', 'node', (event) => {
        const id = event.target.id();
        activeNodeId.value = activeNodeId.value === id ? null : id;
    });
    cy.on('tap', (event) => {
        if (event.target === cy) activeNodeId.value = null;
    });
    themeObserver = new MutationObserver(() => {
        cy?.style(buildGraphStyle(isDarkMode()) as any);
    });
    themeObserver.observe(document.documentElement, { attributes: true, attributeFilter: ['class'] });
};

const renderGraph = () => {
    const built = buildGraph();
    graphNodes.value = built.nodes;
    routeSummaries.value = built.activeRoutes;
    if (activeNodeId.value && !built.nodes.some(node => node.id === activeNodeId.value)) {
        activeNodeId.value = null;
    }
    if (!cy) return;

    const activePathNodeIds = new Set<string>();
    if (built.activeId) {
        activePathNodeIds.add(built.activeId);
        for (const route of built.activeRoutes) {
            for (const id of route.path) activePathNodeIds.add(id);
        }
    }

    const elements: ElementDefinition[] = [];
    for (const node of built.nodes) {
        const classes = [node.online ? 'online' : 'offline'];
        if (node.temporary) classes.push('temporary');
        if (node.allowRelay) classes.push('relay');
        if (node.id === built.activeId) classes.push('active');
        if (built.activeId && !activePathNodeIds.has(node.id)) classes.push('dimmed');
        elements.push({
            data: {
                id: node.id,
                label: `${node.hostname}${node.ipv4 ? `\n${node.ipv4}` : ''}`,
                hostname: node.hostname,
                ipv4: node.ipv4,
                online: node.online,
                temporary: node.temporary,
                allowRelay: node.allowRelay,
                version: node.version,
            },
            classes: classes.join(' '),
        });
    }
    for (const edge of built.edges) {
        const classes: string[] = [edge.kind];
        if (edge.kind === 'route' && edge.data.direct) classes.push('direct');
        if (built.activeId && edge.kind === 'physical') classes.push('hidden');
        elements.push({
            data: {
                id: edge.id,
                source: edge.source,
                target: edge.target,
                label: edge.label,
                ...edge.data,
            },
            classes: classes.join(' '),
        });
    }

    const existingNodeIds = cy.nodes().map(node => node.id()).sort();
    const newNodeIds = built.nodes.map(node => node.id).sort();
    const sameNodes = existingNodeIds.length === newNodeIds.length
        && existingNodeIds.every((id, index) => id === newNodeIds[index]);
    const positions = new Map<string, { x: number; y: number }>();
    if (sameNodes) {
        cy.nodes().forEach(node => {
            positions.set(node.id(), { ...node.position() });
        });
    }

    cy.batch(() => {
        cy!.elements().remove();
        cy!.add(elements);
    });

    if (sameNodes && positions.size > 0) {
        cy.nodes().forEach(node => {
            const position = positions.get(node.id());
            if (position) node.position(position);
        });
    } else {
        cy.layout({
            name: 'dagre',
            rankDir: 'LR',
            nodeSep: 50,
            rankSep: 90,
            padding: 30,
            animate: false,
        } as any).run();
        cy.fit(undefined, 30);
        if (cy.zoom() > 1.8) {
            cy.zoom(1.8);
            cy.center();
        }
    }
};

const loadTopology = async () => {
    if (inFlight) return;
    inFlight = true;
    try {
        const onlineMembers = (props.members ?? []).filter(member => member.online);
        if (onlineMembers.length === 0) {
            snapshots.value = [];
            error.value = undefined;
            return;
        }
        const results = await Promise.allSettled(onlineMembers.map(async (member) => {
            const [routes, peers] = await Promise.all([
                props.api.get_node_routes(member.device_id, props.networkId),
                props.api.get_node_peers(member.device_id, props.networkId),
            ]);
            return { member, routes, peers };
        }));
        const next: Snapshot[] = [];
        for (const result of results) {
            if (result.status === 'fulfilled') next.push(result.value);
        }
        snapshots.value = next;
        error.value = next.length === 0 && onlineMembers.length > 0
            ? t('web.network_detail.topology_error')
            : undefined;
    } catch (e: any) {
        error.value = e?.response?.data?.message ?? String(e);
    } finally {
        loading.value = false;
        inFlight = false;
        renderGraph();
    }
};

const handleVisibility = () => {
    if (!document.hidden) loadTopology();
};

watch(activeNodeId, () => renderGraph());
watch(() => props.members?.length, () => {
    if (snapshots.value.length === 0) loadTopology();
});

onMounted(() => {
    initCytoscape();
    loadTopology();
    pollTimer = window.setInterval(() => {
        if (!document.hidden) loadTopology();
    }, 5000);
    document.addEventListener('visibilitychange', handleVisibility);
    if (container.value) {
        resizeObserver = new ResizeObserver(() => cy?.resize());
        resizeObserver.observe(container.value);
    }
});

onUnmounted(() => {
    window.clearInterval(pollTimer);
    document.removeEventListener('visibilitychange', handleVisibility);
    resizeObserver?.disconnect();
    themeObserver?.disconnect();
    cy?.destroy();
    cy = null;
});
</script>

<template>
    <div class="topology-panel">
        <div class="topology-toolbar">
            <div class="text-sm muted">{{ t('web.network_detail.topology_hint') }}</div>
            <div class="flex items-center gap-2">
                <Tag v-if="activeNode" :value="activeNode.hostname" severity="info" />
                <Button v-if="activeNodeId" :label="t('web.network_detail.topology_reset')" icon="pi pi-times"
                    size="small" text @click="activeNodeId = null" />
            </div>
        </div>

        <div class="topology-canvas-wrap">
            <div ref="container" class="topology-canvas"></div>
            <div v-if="loading && graphNodes.length === 0" class="topology-overlay">
                <ProgressSpinner style="width: 2rem; height: 2rem" />
            </div>
            <div v-else-if="error" class="topology-overlay">
                <Message severity="warn" :closable="false">{{ error }}</Message>
            </div>
            <div v-else-if="graphNodes.length === 0" class="topology-overlay text-sm muted">
                {{ t('web.network_detail.topology_empty') }}
            </div>
        </div>

        <div class="topology-legend">
            <span><i class="legend-dot online"></i>{{ t('web.network_detail.topology_online') }}</span>
            <span><i class="legend-dot offline"></i>{{ t('web.network_detail.topology_offline') }}</span>
            <span><i class="legend-dot temporary"></i>{{ t('web.network_detail.topology_temporary') }}</span>
            <span><i class="legend-line physical"></i>{{ t('web.network_detail.topology_physical') }}</span>
            <span><i class="legend-line route"></i>{{ t('web.network_detail.topology_route') }}</span>
        </div>

        <div v-if="activeNodeId" class="topology-routes">
            <div class="topology-routes-title">
                {{ t('web.network_detail.topology_routes_for', { node: activeNode?.hostname ?? '' }) }}
            </div>
            <div v-if="routeSummaries.length === 0" class="text-sm muted">
                {{ t('web.network_detail.topology_no_routes') }}
            </div>
            <div v-for="route in routeSummaries" :key="route.targetId" class="topology-route-row">
                <span class="font-medium">{{ route.targetHostname }}</span>
                <Tag :value="route.cost === 1 ? t('web.network_detail.topology_p2p') : t('web.network_detail.topology_relay')"
                    :severity="route.cost === 1 ? 'success' : 'warn'" />
                <span v-if="route.cost > 1" class="text-xs muted">
                    {{ t('web.network_detail.topology_via', { node: route.nextHopHostname ?? '?' }) }}
                </span>
                <span class="text-xs muted">{{ formatLatency(route.pathLatency) }}</span>
                <span v-if="route.incomplete" class="text-xs topology-incomplete">
                    {{ t('web.network_detail.topology_incomplete') }}
                </span>
            </div>
        </div>
    </div>
</template>

<style scoped>
.topology-panel {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.topology-toolbar {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
}

.topology-canvas-wrap {
    position: relative;
    overflow: hidden;
    border: 1px solid var(--p-content-border-color);
    border-radius: 8px;
    background: var(--p-content-background);
}

.topology-canvas {
    width: 100%;
    height: clamp(420px, 60vh, 680px);
}

.topology-overlay {
    position: absolute;
    inset: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 16px;
    background: color-mix(in srgb, var(--p-content-background) 78%, transparent);
}

.topology-legend {
    display: flex;
    flex-wrap: wrap;
    gap: 14px;
    align-items: center;
    font-size: 12px;
    color: var(--p-text-muted-color);
}

.topology-legend > span {
    display: inline-flex;
    align-items: center;
    gap: 6px;
}

.legend-dot {
    display: inline-block;
    width: 10px;
    height: 10px;
    border-radius: 50%;
    background: #22c55e;
}

.legend-dot.offline {
    background: #475569;
}

.legend-dot.temporary {
    background: #22c55e;
    border: 2px solid #f59e0b;
}

.legend-line {
    display: inline-block;
    width: 24px;
    height: 0;
    border-top: 2px solid #22c55e;
}

.legend-line.route {
    border-top: 2px dashed #f59e0b;
}

.topology-routes {
    display: flex;
    flex-direction: column;
    gap: 6px;
    padding: 10px 12px;
    border: 1px solid var(--p-content-border-color);
    border-radius: 8px;
    background: var(--p-content-background);
}

.topology-routes-title {
    font-size: 13px;
    font-weight: 600;
}

.topology-route-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 8px;
    font-size: 13px;
}

.topology-incomplete {
    color: var(--p-orange-500);
}
</style>
